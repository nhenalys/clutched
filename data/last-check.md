# Daily restaurant check: 2026-12-20

Read each restaurant's own website (no AI). 50 restaurants: 43 sites read, 7 couldn't be read.

**Prices:** every price and happy-hour time we show is still printed word for word at 19 places. The site now says "Verified 2026-12-20".

**Hours:** opening and closing times all found on the page at 38 places.

## Prices or happy-hour times no longer on the restaurant's page

Check these and update src/deals.json:

- **Mr. Ed's Oyster Bar**: raw half dozen, raw dozen, chargrilled half dozen, chargrilled dozen
- **New Orleans Creole Cookery**: raw half dozen, chargrilled dozen
- **Red Fish Grill**: raw dozen
- **Desire Oyster Bar**: happy hour price
- **Boil Seafood House**: happy hour price, happy hour times, raw half dozen, chargrilled half dozen, chargrilled dozen
- **Superior Seafood & Oyster Bar**: happy hour price
- **Porgy's Seafood Market**: happy hour price, happy hour times
- **The Salted Pearl (St. Roch Market)**: happy hour price, happy hour times
- **Monday Restaurant & Bar**: happy hour price

## Pages that changed since the last check

- **Seaworthy**: [page](https://seaworthynola.com/)
- **New Orleans Creole Cookery**: [page](https://neworleanscreolecookery.com/)
- **Red Fish Grill**: [page](https://www.redfishgrill.com/)
- **Desire Oyster Bar**: [page](https://www.sonesta.com/hotels/la3949-royal-sonesta-new-orleans/dining/desire-oyster-bar)
- **Drago's**: [page](https://www.dragosrestaurant.com/hilton-riverside-new-orleans-menu)
- **Sidecar Patio & Oyster Bar**: [page](https://sidecarnola.com/)
- **Porgy's Seafood Market**: [page](https://porgysseafood.com/)
- **Antoine's**: [page](https://antoines.com/)
- **Holywater**: [page](https://crew.fun/holywater-nola)
- **Mosquito Supper Club**: [page](https://mosquitosupperclub.squarespace.com/)
- **Arnaud's**: [page](https://www.arnaudsrestaurant.com/)
- **Seawitch Restaurant & Oyster Bar**: [page](https://seawitch-nola.com/)

## Couldn't read (data left as it was)

- **Otis**: https://otisseafood.com/: page.goto: net::ERR_EMPTY_RESPONSE at https://otisseafood.com/
- **Acme Oyster House**: https://www.acmeoyster.com/: page.goto: net::ERR_EMPTY_RESPONSE at https://www.acmeoyster.com/
- **Basin Seafood & Spirits**: https://basinneworleans.com/: HTTP 404
- **Casamento's**: https://casamentosrestaurant.com/: page.goto: net::ERR_EMPTY_RESPONSE at https://casamentosrestaurant.com/; https://casamentosrestaurant.com/menu/: page.goto: net::ERR_EMPTY_RESPONSE at https://casamentosrestaurant.com/menu/
- **Coterie Restaurant & Oyster Bar**: https://coterienola.com/: page.goto: net::ERR_CERT_COMMON_NAME_INVALID at https://coterienola.com/
- **Poseidon Oyster & Sushi Bar**: no own website on file
- **New Orleans Marriott lobby bar**: https://www.marriott.com/en-us/hotels/msyla-new-orleans-marriott/overview/: the site showed a bot check (not bypassed)

<details><summary>Hours we show that weren't found on the page (often just written differently)</summary>

- New Orleans Creole Cookery: 21:00
- Porgy's Seafood Market: 15:00, 19:00
- The Salted Pearl (St. Roch Market): 11:00, 21:00, 22:00
- Monday Restaurant & Bar: 21:00
- Le Bon Temps Roulé: call

</details>

