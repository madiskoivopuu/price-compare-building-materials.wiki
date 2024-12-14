# Verification for - [As a user, I want the search results to be returned in less than 30 seconds to ensure a fast and responsive experience](https://github.com/madiskoivopuu/price-compare-wiki/wiki/User-Stories#nfr5-should-have-as-a-user-i-want-the-search-results-to-be-returned-in-less-than-30-seconds-to-ensure-a-fast-and-responsive-experience-uc-1-uc-2-uc-3).

JMeter was used to simulate 8 users doing searches at the same time on the website. The configuration can be found [here](https://github.com/madiskoivopuu/price-compare-wiki/blob/main/ematerjal.jmx).

After running the tests, the results were as follows:
![image](https://github.com/user-attachments/assets/2b428985-96e6-422e-8da7-7e218292bc2b)

The average search time (26257ms) was less than 30 seconds, which means that this requirement has been met (mostly). The standard deviation is about 30 seconds, so this means that a search can finish instantly for some users, whereas for others it could take more than 30 seconds. But again, on average the search time was below the 30 second threshold.

# Verification for - [As a user, I want the platform to always display up to date information that is not older than the moment when search button was clicked regarding prices and availability to avoid confusion with outdated data.](https://github.com/madiskoivopuu/price-compare-wiki/wiki/User-Stories#nfr2-must-have-as-a-user-i-want-the-platform-to-always-display-up-to-date-information-that-is-not-older-than-the-moment-when-search-button-was-clicked-regarding-prices-and-availability-to-avoid-confusion-with-outdated-data-uc-1-uc-2-uc-3)

For this test, a search with a very broad keyword (just the letter "a") was used. This would return the largest amount of products. Then, 5 products were randomly selected from the search results and checked that the following details match:
1) price on ematerjal.ee and on the vendor's store (only the price without customer discount)
2) location-stock information on ematerjal.ee and on the vendor's store

The following products were verified after the search result was complete:
1) Kardinasiini A lõpuklamber valge 2tk - price matches, but regarding location-stock dropdown - Põltsamaa shows incorrect info
2) Kaitseprillid Haushalt SF121-A, kollane - price matches, but location info is incorrect - ematerjal.ee shows 0 qty, though no info is available at all for that product.
3) Üleminek Electraline, 16 A, 220 V - price matches, stock quantity is also correct
4) SEINAVÄRV VIVACOLOR ACRYLATE MATT A 0,9L - price matches, stock quantity is correct
5) UNIVERSAALVÄRV VIVACOLOR UNIVERSAL AKVA 0,9L VALGE (A) MATT - price matches, stock quantity is correct but there is a weird bug with one location in the dropdown showing incorrect address

In conclusion, this requirement was not met since some stock information shown on ematerjal.ee was incorrect.