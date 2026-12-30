// Scrapes TCGPlayer market + listing prices for EVERY card in cards.json,
// on a periodic 2-hour schedule (scrape-tcg-prices.yml) rather than
// on-demand. Supersedes the earlier on-demand design
// (trigger-tcg-price.js/get-tcg-price.js/scrape-tcg-price.js, keyed on a
// single card at a time) -- those can be removed/left undeployed.
//
// Why Playwright (not a plain fetch(), unlike enrich-events.js): TCGPlayer
// is a Vue single-page app -- confirmed live via view-source, the raw HTML
// response is just an empty `<div id="app">` shell with no price data at
// all. Everything is rendered client-side by JS after the page loads, so a
// real browser is required.
//
// Output: tcg-prices.json, a flat map keyed by lowercased card name,
// committed to the repo -- same convention as cards.json/events.json/
// discord.json, fetched directly by the client with no Netlify Function
// involved for reads. This also sidesteps the CORS restriction the earlier
// Netlify-Function-based design had when tested from a non-whitelisted
// origin (e.g. a local file) -- a same-origin static JSON fetch has no
// such restriction.
//
// Search results page structure (confirmed live via browser inspection --
// this is what a rendered page actually contains, which view-source never
// shows for this SPA):
//   <section class="product-card__product">
//     <span class="product-card__title truncate">Card Name</span>       <- exact match target
//                                                                          (foil variants append " (Foil)" to this
//                                                                          same field -- no separate class/flag)
//     <span class="inventory__price-with-shipping">$6.28</span>        <- lowest listing PLUS shipping
//     <span class="product-card__price--value">$4.99</span>            <- lowest listing on its own
//
// The with-shipping figure was being read first and written out as "listingPrice", which the
// app shows beside Market. It is not the same number: it has postage folded into it, and on
// a cheap card that is most of the price. Measured across the 2,928 printing rows in the
// live file, 354 of them sit more than three dollars above their own market price, while the
// cards under a dollar sit a few cents BELOW it -- which is what a mixture looks like, some
// tiles answering with shipping and the rest falling through to the plain figure.
// The plain figure is now preferred and the with-shipping one kept only as a fallback, so a
// tile that offers nothing else still yields a price rather than none. Which one was used is
// counted and printed at the end of a run.
//     <span class="product-card__market-price--value">$6.44</span>     <- TCGPlayer's own Market Price
//   </section>
// Matching a card to the correct tile: exact (trimmed, case-insensitive)
// title match against the card's name for the NON-FOIL price, and an exact
// match against "<name> (Foil)" for the FOIL price. Because foil tiles are
// a distinct search result whose title is just the name plus " (Foil)",
// both are captured from the same results page in one navigation.
//
// Output shape per card (foil block only present when a foil tile exists):
//   {
//     name, marketPrice, marketPriceText, listingPrice, listingPriceText,
//     found, updatedAt,
//     foil: { marketPrice, marketPriceText, listingPrice, listingPriceText, found }
//   }
//
// SCALE WARNING: this is a much bigger scrape than any other script in
// this repo -- one full page navigation PER CARD (1000+), not a handful of
// API calls. A single browser/page is reused across all cards (not
// relaunched per card) to keep this tractable, with a short delay between
// each card's search to go easier on TCGPlayer's bot detection than
// hammering it as fast as possible would. Even so, a run of this size is
// inherently more likely to eventually get rate-limited or blocked than
// any of the other scrapers here, which only make a handful of requests.
// If that happens mid-run, whatever cards were already scraped are still
// merged into the existing tcg-prices.json (a card's last known price is
// kept until a future run actually replaces it) rather than the whole
// run's progress being discarded.

const fs = require('fs');
const { chromium } = require('playwright');

// The card list to price. The workflow points this at the app's own card list (Sorcery-Data's
// cards.json, fetched just before the run) through CARDS_FILE: this repo's cards.json stopped
// updating on 2026-08-28 at 1,100 cards, so cards added since -- Frost Mage vs Lavamancer's 69 new
// ones among them -- were never searched for and had no price. Run by hand without CARDS_FILE,
// it reads this repo's cards.json as before.
const CARDS_FILE = process.env.CARDS_FILE || 'cards.json';
const OUT_FILE = 'tcg-prices.json';
const DELAY_MS = 1200;       // pause between each card's search
const NAV_TIMEOUT_MS = 30000;
const RESULT_TIMEOUT_MS = 15000;

// Promo sets are scraped page-by-page and labelled from THIS list, not from the
// per-tile set text (which TCGPlayer varies by what's in stock, so it's
// unreliable). Add more { slug, name } here as new promo sets appear.
const PROMO_SETS = [
  { slug: 'arthurian-legends-promo', name: 'Arthurian Legends Promo' },
  { slug: 'dust-reward-promos',      name: 'Dust Reward Promos' },
  // TCGPlayer's third Sorcery promo set (4 products: the Store Welcome Kit's Appurrentice Wizard and
  // Grandmeowster Wizard, each non-foil and foil -- see PROMO_NAME_OF). Its slug follows the other
  // two's form; the run log's 'Promo set "Welcome Kit Promos": N tiles' line confirms it -- 0 would
  // mean the slug is wrong.
  { slug: 'welcome-kit-promos',      name: 'Welcome Kit Promos' }
];

// Promos TCGPlayer lists under a name of their own rather than the card's. The Store Welcome Kit's
// two cat promos are Apprentice Wizard and Grandmaster Wizard as cards, but "Appurrentice Wizard"
// and "Grandmeowster Wizard" by name (sorcerytcg.com/welcomekit) -- so a search for the card's name
// never finds them, and only the Welcome Kit Promos set page carries them. Their prices are filed
// under the card they are, with TCGPlayer's own name kept beside them (tcgName). Compared with case,
// spaces and punctuation ignored; "Apurrentice" is a spelling some shops use.
const PROMO_NAME_OF = {
  appurrenticewizard: 'Apprentice Wizard',
  apurrenticewizard: 'Apprentice Wizard',
  grandmeowsterwizard: 'Grandmaster Wizard'
};
function promoCardName(name) {
  const k = (name || '').toLowerCase().replace(/[^a-z0-9]/g, '');
  return PROMO_NAME_OF[k] || name;
}
const PROMO_MAX_PAGES = 10;

function keyFor(name) {
  return name.trim().toLowerCase();
}

/* A title or a name as it is compared: case, accents and curly quotes set aside, so "Älvalinne Dryads" is the
   same card whether TCGplayer writes it so or "Alvalinne Dryads" (the app's own search compares them alike). */
function foldName(s) {
  return String(s || '').normalize('NFD').replace(/[\u0300-\u036f]/g, '')
    .replace(/[\u2018\u2019\u02BC]/g, "'").replace(/[\u201C\u201D]/g, '"')
    .toLowerCase().replace(/\s+/g, ' ').trim();
}
/* A set's name as it is compared, the app's _normSet: letters and digits only ("Frost Mage vs Lavamancer" is
   the card data's "Frost Mage Vs. Lavamancer"). */
function normSet(s) {
  return String(s || '').toLowerCase().replace(/[^a-z0-9]/g, '');
}
/* The Sorcery sets, from the card data's own printings (its "Promo" aside: promos are priced by the promo-set
   pass below). A tile of any other set is another game's product. Filled in main(). */
let SORCERY_SETS = new Set();
/* What was set aside over the run, for the log: other games' tiles, and cards with no Sorcery tile at all */
const OTHER_GAMES = { tiles: 0, cards: [], sets: {} };
/* A tile's title read against the card's name: its kind (TCGplayer's bracketed suffix -- the same reading as the
   app's _tcgParseSearch), or null when it is another card. */
function titleKind(title, cardName) {
  const t = foldName(title), n = foldName(cardName);
  if (t === n) return 'Normal';
  if (t.indexOf(n) !== 0) return null;
  const rest = t.slice(n.length).replace(/[^a-z]/g, '');
  if (rest === 'foil') return 'Foil';
  if (rest === 'boxtopper') return 'Box Topper';
  if (rest === 'boxtopperfoil' || rest === 'foilboxtopper') return 'Box Topper Foil';
  return null;
}

// A promo set's page also carries tiles that are not in the set at all -- other games' products
// (Pokemon, Yu-Gi-Oh!, Magic) that were being filed as Sorcery promos, the same twenty under every
// promo set. A tile belongs only if its title is a Sorcery card's name, alone or with TCGPlayer's
// tag after it: "Sir Lancelot (Team Covenant)", "Foot Soldier (River)".
const TAGGED = /^(.*?)\s*\(([^()]*)\)\s*$/;
function isSorceryTitle(name, cardNames) {
  const n = (name || '').trim().toLowerCase();
  if (!n) return false;
  if (cardNames.has(n)) return true;
  const m = TAGGED.exec(n);
  return !!(m && cardNames.has(m[1].trim()));
}

function parsePrice(text) {
  if (!text) return null;
  const n = parseFloat(text.replace(/[^0-9.]/g, ''));
  return isNaN(n) ? null : n;
}

function sleep(ms) {
  return new Promise((resolve) => setTimeout(resolve, ms));
}

// Build the price object for a single matched tile (or a "not found" shell).
/* Which element the listing price came from, over the whole run. A run that reports
   everything as "with-shipping" means the plain selectors are gone and this needs looking at
   again; one that reports "none" for many tiles means the listing price is missing rather
   than wrong. Either way it is stated instead of guessed at. */
const LISTING_SOURCES = {};
function noteListingSource(tile) {
  if (!tile) return;
  const k = tile.listingFrom || 'unknown';
  LISTING_SOURCES[k] = (LISTING_SOURCES[k] || 0) + 1;
  /* When both are on the tile, the gap between them IS the postage -- worth seeing once,
     because it is the size of the error this is correcting. */
  if (tile.listingFrom && tile.listingFrom !== 'with-shipping' && tile.listingShipText) {
    const plain = parsePrice(tile.listingText), ship = parsePrice(tile.listingShipText);
    if (plain != null && ship != null && ship > plain) {
      LISTING_SOURCES._shippingSeen = (LISTING_SOURCES._shippingSeen || 0) + 1;
      LISTING_SOURCES._shippingTotal = (LISTING_SOURCES._shippingTotal || 0) + (ship - plain);
    }
  }
}

function priceFromTile(tile) {
  if (!tile) {
    return { marketPrice: null, marketPriceText: null, listingPrice: null, listingPriceText: null, found: false };
  }
  return {
    marketPrice: parsePrice(tile.marketText),
    marketPriceText: tile.marketText || null,
    listingPrice: parsePrice(tile.listingText),
    listingPriceText: tile.listingText || null,
    found: true
  };
}

async function scrapeOne(page, cardName) {
  /* productLineName, as the promo pass's pages have it: the search alone is not kept to Sorcery, and other games'
     cards of the same name filled the 24 tiles of the results' page -- in the 2026-12-30 file a third of the price
     rows were theirs (Fireball's 24 were all Magic, Yu-Gi-Oh! and others), and 92 cards (Aino, Bedrock, Frog ...)
     had no Sorcery tile on the page at all. */
  const url = 'https://www.tcgplayer.com/search/sorcery-contested-realm/product?productLineName=sorcery-contested-realm&q=' +
    encodeURIComponent(cardName) + '&view=grid';
  await page.goto(url, { waitUntil: 'domcontentloaded', timeout: NAV_TIMEOUT_MS });
  await page.waitForSelector('.product-card__product', { timeout: RESULT_TIMEOUT_MS }).catch(() => {});

  // DEBUG: set TCG_DEBUG_HTML=1 (optionally TCG_DEBUG_CARD="Card Name") to print
  // the rendered outerHTML of each matching product tile to the log, so the exact
  // price/set selectors can be confirmed. No effect on normal runs.
  if (process.env.TCG_DEBUG_HTML && !scrapeOne._dbgDone) {
    const dbgCard = (process.env.TCG_DEBUG_CARD || '').toLowerCase();
    if (!dbgCard || cardName.toLowerCase() === dbgCard) {
      scrapeOne._dbgDone = true;
      try {
        const htmls = await page.$$eval('.product-card__product', (ns) => ns.map((n) => n.outerHTML));
        console.log('\n===== TCG_DEBUG tiles for "' + cardName + '" (' + htmls.length + ' tiles) =====');
        htmls.forEach((hh, i) => console.log('\n----- tile ' + i + ' -----\n' + hh));
        console.log('\n===== end TCG_DEBUG =====\n');
      } catch (e) { console.log('TCG_DEBUG dump failed:', e.message); }
    }
  }

  const tiles = await page.$$eval('.product-card__product', (nodes) =>
    nodes.map((el) => {
      const q = (sel) => { const e = el.querySelector(sel); return e ? e.textContent.trim() : ''; };
      // Set name selector: TCGPlayer's markup varies, so try a few known
      // candidates and fall back to empty. VERIFY THIS against a live search
      // page -- if `set` comes back empty, per-printing matching in the app
      // won't find anything (see note at top of file).
      const set = q('.product-card__set-name') ||
                  q('.product-card__set-name__variant') ||
                  q('.product-card__subtitle') ||
                  q('.product-card__group') || '';
      const rarity = q('.product-card__rarity') || q('.product-card__rarity__variant') || '';
      return {
        title: q('.product-card__title'),
        /* Cheapest-first, and shipping last. Every candidate is returned as well, so a run
           can say what it actually found rather than only what it chose. */
        listingText: q('.product-card__price--value') ||
                     q('.product-card__price') ||
                     q('.inventory__price') ||
                     q('.inventory__price-with-shipping') || '',
        listingFrom: (q('.product-card__price--value') ? 'price--value'
                    : q('.product-card__price')        ? 'product-card__price'
                    : q('.inventory__price')           ? 'inventory__price'
                    : q('.inventory__price-with-shipping') ? 'with-shipping' : 'none'),
        listingShipText: q('.inventory__price-with-shipping') || '',
        marketText: q('.product-card__market-price--value') ||
                    q('.product-card__market-price .product-card__market-price--value') ||
                    q('[class*="market-price"] [class*="value"]') ||
                    q('.product-card__market-price') || '',
        set: set,
        rarity: rarity
      };
    })
  );

  /* Only this card's tiles of a Sorcery set: another game's card of the same name is not this card, whatever
     its title (a promo tile's set text is unreliable, and promos are priced from their own pages below). */
  const mine = tiles.filter((t) => {
    const kind = titleKind(t.title, cardName);
    if (!kind) return false;
    if (/promo/i.test(t.set || '') || SORCERY_SETS.has(normSet(t.set))) { t.kind = kind; return true; }
    OTHER_GAMES.tiles++;
    OTHER_GAMES.sets[t.set || '(none)'] = (OTHER_GAMES.sets[t.set || '(none)'] || 0) + 1;
    return false;
  });
  if (!mine.length) OTHER_GAMES.cards.push(cardName);

  // Non-foil tile: its exact title. Foil tile: "<name> (Foil)". Of this card's own tiles only.
  const match = mine.find((t) => t.kind === 'Normal');
  const foilMatch = mine.find((t) => t.kind === 'Foil');

  // Per-printing prices: every tile belonging to THIS card, one entry per set and finish -- Normal, Foil, and
  // its box toppers ("Box Topper", "Box Topper Foil"), which the app prices only as the topper they are. A
  // printing that isn't listed on TCGPlayer simply won't appear here, so the app shows no price for it.
  const prints = mine
    .map((t) => {
      const p = priceFromTile(t);
      return {
        set: t.set || '',
        finish: t.kind,
        rarity: t.rarity || '',
        marketPrice: p.marketPrice,
        marketPriceText: p.marketPriceText,
        listingPrice: p.listingPrice,
        listingPriceText: p.listingPriceText
      };
    })
    .filter((p) => p.marketPriceText || p.listingPriceText);

  tiles.forEach(noteListingSource);
  const base = priceFromTile(match);
  const result = {
    name: cardName,
    marketPrice: base.marketPrice,
    marketPriceText: base.marketPriceText,
    listingPrice: base.listingPrice,
    listingPriceText: base.listingPriceText,
    found: base.found,
    updatedAt: Date.now()
  };

  // Only attach a foil block when a foil tile actually exists, so the client
  // can show a "Foil" line for cards that have foils and omit it otherwise.
  if (foilMatch) {
    result.foil = priceFromTile(foilMatch);
  }
  // Per-printing prices (set + finish), when any were found.
  if (prints.length) {
    result.prints = prints;
  }

  return result;
}

// Walk a promo set's pages directly and return one entry per tile, labelled
// with the KNOWN set name (from PROMO_SETS) rather than the unreliable per-tile
// set text.
async function scrapePromoSet(page, slug, setName) {
  const out = [];
  for (let pageNum = 1; pageNum <= PROMO_MAX_PAGES; pageNum++) {
    const url = 'https://www.tcgplayer.com/search/sorcery-contested-realm/' + slug +
      '?productLineName=sorcery-contested-realm&view=grid&setName=' + slug + '&page=' + pageNum;
    await page.goto(url, { waitUntil: 'domcontentloaded', timeout: NAV_TIMEOUT_MS });
    const hasTiles = await page.waitForSelector('.product-card__product', { timeout: RESULT_TIMEOUT_MS })
      .then(() => true).catch(() => false);
    if (!hasTiles) break;
    const tiles = await page.$$eval('.product-card__product', (nodes) =>
      nodes.map((el) => {
        const q = (sel) => { const e = el.querySelector(sel); return e ? e.textContent.trim() : ''; };
        return {
          title: q('.product-card__title'),
          listingText: q('.product-card__price--value') ||
                       q('.product-card__price') ||
                       q('.inventory__price') ||
                       q('.inventory__price-with-shipping') || '',
          listingFrom: (q('.product-card__price--value') ? 'price--value'
                      : q('.product-card__price')        ? 'product-card__price'
                      : q('.inventory__price')           ? 'inventory__price'
                      : q('.inventory__price-with-shipping') ? 'with-shipping' : 'none'),
          marketText: q('.product-card__market-price--value') ||
                      q('[class*="market-price"] [class*="value"]') || q('.product-card__market-price') || ''
        };
      })
    );
    if (!tiles.length) break;
    tiles.forEach((t) => {
      if (!t.title) return;
      const isFoil = /\(foil\)\s*$/i.test(t.title);
      const name = t.title.replace(/\s*\(foil\)\s*$/i, '').trim();
      const p = priceFromTile(t);
      out.push({
        name: name,
        set: setName,
        finish: isFoil ? 'Foil' : 'Normal',
        marketPrice: p.marketPrice, marketPriceText: p.marketPriceText,
        listingPrice: p.listingPrice, listingPriceText: p.listingPriceText
      });
    });
    await sleep(DELAY_MS);
  }
  return out;
}

async function main() {
  if (!fs.existsSync(CARDS_FILE)) {
    console.error('cards.json not found -- nothing to scrape.');
    process.exit(1);
  }
  const cardsData = JSON.parse(fs.readFileSync(CARDS_FILE, 'utf8'));
  const cards = Array.isArray(cardsData.cards) ? cardsData.cards : [];
  if (!cards.length) {
    console.error('cards.json has no cards -- nothing to scrape.');
    process.exit(1);
  }
  cards.forEach((c) => (Array.isArray(c.prints) ? c.prints : []).forEach((pr) => {
    if (pr && pr.set && !/promo/i.test(pr.set)) SORCERY_SETS.add(normSet(pr.set));
  }));
  console.log('Sorcery sets: ' + [...SORCERY_SETS].join(', '));

  // Merge into whatever's already there -- a card this run fails to reach
  // (error, or the run gets cut off) keeps its last known price instead of
  // losing it.
  let results = {};
  if (fs.existsSync(OUT_FILE)) {
    try {
      results = JSON.parse(fs.readFileSync(OUT_FILE, 'utf8')) || {};
    } catch (e) {
      console.warn('Could not parse existing tcg-prices.json, starting fresh:', e.message);
    }
  }

  const browser = await chromium.launch({ headless: true });
  const page = await browser.newPage({
    userAgent: 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/124.0 Safari/537.36'
  });

  let found = 0, notFound = 0, failed = 0, foilFound = 0;
  for (let i = 0; i < cards.length; i++) {
    const name = cards[i].n;
    if (!name) continue;
    try {
      const result = await scrapeOne(page, name);
      results[keyFor(name)] = result;
      if (result.found) found++; else notFound++;
      if (result.foil && result.foil.found) foilFound++;
    } catch (e) {
      console.warn('Failed to scrape "' + name + '":', e.message);
      failed++;
      // Deliberately not writing anything for this card -- whatever was
      // already in `results` for it (from a previous run) is left as-is.
    }
    if (i % 25 === 0) console.log('Progress: ' + (i + 1) + '/' + cards.length + ' (found=' + found + ' foil=' + foilFound + ' notFound=' + notFound + ' failed=' + failed + ')');
    await sleep(DELAY_MS);
  }

  // ---- Promo-set pass ----
  // The per-card search mislabels promo tiles' set names, so drop every promo
  // entry captured above, then re-add them from the promo SET pages where the
  // set name is known for certain.
  Object.keys(results).forEach((k) => {
    const e = results[k];
    if (e && Array.isArray(e.prints)) e.prints = e.prints.filter((x) => !/promo/i.test(x.set || ''));
  });
  const cardNames = new Set(cards.map((c) => (c.n || '').trim().toLowerCase()).filter(Boolean));
  // Earlier runs left other games' products in the file as entries of their own. With their
  // promo rows gone (just above) they hold nothing -- not found, no printings -- and are no card's,
  // so they are taken out.
  let strays = 0;
  Object.keys(results).forEach((k) => {
    const e = results[k];
    if (isSorceryTitle(k, cardNames)) return;
    if (e && (e.found || (Array.isArray(e.prints) && e.prints.length))) return;
    delete results[k]; strays++;
  });
  if (strays) console.log('Removed ' + strays + ' entries that are no Sorcery card (other games\' products from earlier promo passes).');
  for (const ps of PROMO_SETS) {
    try {
      const all = await scrapePromoSet(page, ps.slug, ps.name);
      all.forEach((pe) => { const cn = promoCardName(pe.name); if (cn !== pe.name) { pe.tcgName = pe.name; pe.name = cn; } });
      const promoEntries = all.filter((pe) => isSorceryTitle(pe.name, cardNames));
      // what was left out is named, so a promo of TCGPlayer's own name that is not yet in
      // PROMO_NAME_OF shows up in the log instead of going missing without a word
      const leftOut = [...new Set(all.filter((pe) => !isSorceryTitle(pe.name, cardNames)).map((pe) => pe.name))];
      console.log('Promo set "' + ps.name + '": ' + promoEntries.length + ' tiles' +
        (leftOut.length ? ' (' + (all.length - promoEntries.length) + ' other tiles on the page left out: ' + leftOut.slice(0, 40).join(' | ') + ')' : ''));
      promoEntries.filter((pe) => pe.tcgName).forEach((pe) => console.log('   "' + pe.tcgName + (pe.finish === 'Foil' ? ' (Foil)' : '') + '" priced as ' + pe.name + ' (' + pe.finish + ')'));
      promoEntries.forEach((pe) => {
        const key = keyFor(pe.name);
        let entry = results[key];
        if (!entry) {
          entry = results[key] = { name: pe.name, marketPrice: null, marketPriceText: null,
            listingPrice: null, listingPriceText: null, found: false, updatedAt: Date.now(), prints: [] };
        }
        if (!Array.isArray(entry.prints)) entry.prints = [];
        entry.prints = entry.prints.filter((x) => !(x.set === ps.name && (x.finish || '') === (pe.finish || '')));
        const row = { set: pe.set, finish: pe.finish,
          marketPrice: pe.marketPrice, marketPriceText: pe.marketPriceText,
          listingPrice: pe.listingPrice, listingPriceText: pe.listingPriceText };
        if (pe.tcgName) row.tcgName = pe.tcgName;
        entry.prints.push(row);
      });
    } catch (e) {
      console.warn('Promo set "' + ps.name + '" failed:', e.message);
    }
  }

  await browser.close();

  /* With the search kept to Sorcery there should be none of these: a set named here that is Sorcery's after all
     (box toppers filed under a set of their own, say) belongs in SORCERY_SETS's reading, and says so */
  const _os = Object.keys(OTHER_GAMES.sets).sort((a, b) => OTHER_GAMES.sets[b] - OTHER_GAMES.sets[a]);
  console.log('Tiles of this card\'s name set aside as no Sorcery set\'s: ' + OTHER_GAMES.tiles +
    (_os.length ? ' (by set: ' + _os.slice(0, 40).map((k) => k + ' ' + OTHER_GAMES.sets[k]).join(' | ') + ')' : ''));
  console.log('Cards with no Sorcery tile: ' + OTHER_GAMES.cards.length +
    (OTHER_GAMES.cards.length ? ' (' + OTHER_GAMES.cards.slice(0, 60).join(' | ') + ')' : ''));

  fs.writeFileSync(OUT_FILE, JSON.stringify(results, null, 2));
  console.log('Done. ' + found + ' found (' + foilFound + ' with foil), ' + notFound + ' not found on TCGPlayer, ' + failed + ' failed, ' + cards.length + ' total cards. Wrote ' + OUT_FILE + '.');
  const seen = LISTING_SOURCES._shippingSeen || 0;
  console.log('Listing prices read from: ' + JSON.stringify(
    Object.keys(LISTING_SOURCES).filter((k) => k[0] !== '_')
      .reduce((o, k) => { o[k] = LISTING_SOURCES[k]; return o; }, {})));
  if (seen) {
    console.log('Tiles carrying both figures: ' + seen +
      ', postage averaging $' + ((LISTING_SOURCES._shippingTotal / seen).toFixed(2)) +
      ' -- that is what the old reading was adding.');
  }
}

main().catch((e) => {
  console.error('Unhandled error:', e);
  process.exit(1);
});
