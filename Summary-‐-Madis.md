During iteration 1, I helped set up the initial frontend project & brainstorm for questions to ask from the customer. 

At the start of iteration 2, I set up [the initial pipeline](https://github.com/BILD-emat/price-compare-building-materials/pull/52) to build the front- and backend subprojects and run unit tests on them. I also took part of creating the sequence diagram for how the backend application should work.

Throughout iteration 2-4, I worked on implementing 4 stores ( [K-rauta](https://github.com/BILD-emat/price-compare-building-materials/pull/60), [ESPAK](https://github.com/BILD-emat/price-compare-building-materials/pull/90), [Decora](https://github.com/BILD-emat/price-compare-building-materials/pull/100), [Puumarket](https://github.com/BILD-emat/price-compare-building-materials/pull/143) ) and speeding up the search process internally for every store, by batch sending 20 concurrent requests at a time for slower API endpoints.
Additionally I integrated extra features for some of these stores when the customer's requiremets changed, such as:
- [Improve ESPAK search speed, add category search](https://github.com/BILD-emat/price-compare-building-materials/pull/111)
- [Give all store locations a Google Maps link](https://github.com/BILD-emat/price-compare-building-materials/pull/153)
- [Creating the initial filters endpoint in BE](https://github.com/BILD-emat/price-compare-building-materials/pull/164) (mixed commits)
- [Applying feedback from Peer Review](https://github.com/BILD-emat/price-compare-building-materials/pull/170)
- [... and various other features & bugfixes, which don't deserve to be brought out separately](https://github.com/BILD-emat/price-compare-building-materials/pulls?q=is%3Apr+is%3Aclosed+author%3Amadiskoivopuu)