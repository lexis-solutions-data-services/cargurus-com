![banner](https://lexis-solutions-apify.fra1.cdn.digitaloceanspaces.com/banners/cargurus.png)

## What does CarGurus Scraper do

## 📊 Actor Stats

| Stat | Value |
|------|-------|
| **Version** | `0.2.5` |
| **Last Update** | Dec 1, 2025 |

---



## 💻 Integration Examples

This repository includes example code showing how to integrate the `cargurus-com` actor into your projects.

You can find example implementations in the [`examples/`](./examples) folder:
- **TypeScript/JavaScript**: See [`examples/typescript/`](./examples/typescript) for a complete TypeScript example
- **Python**: See [`examples/python/`](./examples/python) for a complete Python example

Each example includes:
- Ready-to-use code templates
- Setup instructions
- Documentation links

---



CarGurus Scraper helps you extract vehicle listings data from **cargurus.com**, one of the largest online automotive marketplaces in the United States.

<p align="center">
  <img src="https://apify-image-uploads-prod.s3.us-east-1.amazonaws.com/DevbkY3adMTBuoECt-actor-UUj5ATFEKYIQmW885-dEtvecR4IB-images_%282%29.png" alt="Cargurus.com Scraper" style="height: 60px; margin-right: 15px;" /><a href="https://apify.com/lexis-solutions/cargurus-com" target="_blank">
    <img src="https://img.shields.io/badge/Try%20it%20on-Apify-0066FF?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNDA4IiBoZWlnaHQ9IjQwOCIgdmlld0JveD0iMCAwIDQwOCA0MDgiIGZpbGw9Im5vbmUiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+CjxnIGNsaXAtcGF0aD0idXJsKCNjbGlwMF8zNDFfNDE1NykiPgo8cGF0aCBkPSJNMjE4LjY5NSAxMDRIMzAwLjk3QzMwMi42NDMgMTA0IDMwNCAxMDUuMzU3IDMwNCAxMDcuMDNWMjMyLjc2NkMzMDQgMjM1Ljc3OCAzMDAuMDgzIDIzNi45NDUgMjk4LjQzNCAyMzQuNDI1TDIxNi4xNTkgMTA4LjY5QzIxNC44NDEgMTA2LjY3NCAyMTYuMjg3IDEwNCAyMTguNjk1IDEwNFoiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik0xODkuMzA1IDEwNEgxMDcuMDNDMTA1LjM1NyAxMDQgMTA0IDEwNS4zNTcgMTA0IDEwNy4wM1YyMzIuNzY2QzEwNCAyMzUuNzc4IDEwNy45MTcgMjM2Ljk0NSAxMDkuNTY2IDIzNC40MjVMMTkxLjg0IDEwOC42OUMxOTMuMTU5IDEwNi42NzQgMTkxLjcxMyAxMDQgMTg5LjMwNSAxMDRaIiBmaWxsPSJ3aGl0ZSIvPgo8cGF0aCBkPSJNMjAyLjU5MSAyMDQuNjY4TDEwOS4xMjcgMjk4LjgzNUMxMDcuMjI5IDMwMC43NDcgMTA4LjU4MyAzMDQgMTExLjI3OCAzMDRIMjk2LjhDMjk5LjQ4MyAzMDQgMzAwLjg0MiAzMDAuNzcgMjk4Ljk2NyAyOTguODUyTDIwNi45MDggMjA0LjY4NUMyMDUuNzI2IDIwMy40NzUgMjAzLjc4MiAyMDMuNDY4IDIwMi41OTEgMjA0LjY2OFoiIGZpbGw9IndoaXRlIi8+CjwvZz4KPGRlZnM+CjxjbGlwUGF0aCBpZD0iY2xpcDBfMzQxXzQxNTciPgo8cmVjdCB3aWR0aD0iMjAwIiBoZWlnaHQ9IjIwMCIgZmlsbD0id2hpdGUiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDEwNCAxMDQpIi8+CjwvY2xpcFBhdGg+CjwvZGVmcz4KPC9zdmc+Cg==&logoColor=white" alt="Try it on Apify" style="border-radius: 12px; height: 60px;" />
  </a>
</p>


You can extract detailed vehicle information including prices, mileage, dealer ratings, market value analysis, and other key details from the website. CarGurus Scraper supports REST API which gives you access to the extracted dataset, enables you to download it in various formats and use it in other applications.

## What data can I extract from CarGurus with a web scraper

With this web scraping tool, you can extract the following data from CarGurus:

<table>
<tr>
<td>🚗 Vehicle name & brand</td>
<td>💰 Price & availability</td>
</tr>
<tr>
<td>📍 Body type</td>
<td>🔢 ID (VIN)</td>
</tr>
<tr>
<td>📝 Description</td>
<td>⚙️ Engine details</td>
</tr>
<tr>
<td>🛣️ Drive configuration</td>
<td>⛽ Fuel efficiency & type</td>
</tr>
<tr>
<td>🎨 Exterior & interior colors</td>
<td>🖼️ Vehicle images</td>
</tr>
<tr>
<td>📅 Model year</td>
<td>⚡ Transmission</td>
</tr>
<tr>
<td>🏷️ Deal rating & deal score</td>
<td>📉 IMV price & price differential</td>
</tr>
<tr>
<td>📏 Mileage & unit mileage</td>
<td>🗂️ Stock number & listing type</td>
</tr>
<tr>
<td>📡 Listing source & IDs (make/model/entity)</td>
<td>🧩 Trim & body group IDs</td>
</tr>
<tr>
<td>🏪 Dealer name, type & franchise</td>
<td>⭐ Dealer rating & reviews</td>
</tr>
<tr>
<td>📞 Contact info (phone/SMS)</td>
<td>🗺️ Distance, city, state, ZIP & map link</td>
</tr>
<tr>
<td>💳 Financing options</td>
<td>🛍️ How to shop (pickup/transfer)</td>
</tr>
<tr>
<td>⛽ City/Highway/Combined MPG</td>
<td>🛡️ Safety rating</td>
</tr>
</table>

## Why scrape CarGurus.com

CarGurus.com is a leading automotive marketplace known for its deal rating system and price analysis. Scraping CarGurus.com can help you:

- Compare vehicle prices and deal ratings
- Monitor dealer inventory and ratings
- Research market values in specific regions
- Track price drops and market trends
- Identify the best deals in your area

## How to use CarGurus Scraper

CarGurus Scraper is designed for easy and fast start even if you've never extracted data from websites before. Here's how you can extract data from CarGurus:

1. Create a free Apify account using your email
2. Open CarGurus Scraper on the Apify platform
3. Click on the **Try for free** button
4. Enter your search parameters or start URLs
5. Click on the **Start** button and wait for the data to be extracted
6. Download your data in JSON, XML, CSV, Excel, or HTML

## Input

The actor accepts the following input parameters:

- `zipcode` (string, required) - Zip code to search in
- `make` (string, required) - Vehicle make to search for
- `model` (string, optional) - Vehicle model to search for
- `condition` (string, required) - Vehicle condition ("new", "used", or "certified")
- `maxItems` (integer, required) - Maximum number of listings to scrape

Example:

```json
{
  "zipcode": "90210",
  "make": "Toyota",
  "model": "Camry",
  "condition": "used",
  "maxItems": 10
}
```

## Output

The scraped data will be saved as a dataset. Each item will represent a vehicle listing. You can download your data in various formats: JSON, JSONL, HTML table, CSV, Excel spreadsheet, or NDJSON.

Example of the output format:

```json
{
  "id": "4T1G11AKXMU488241",
  "sku": 422018236,
  "name": "2021 Toyota Camry SE FWD",
  "url": "https://www.cargurus.com/Cars/inventorylisting/vdp.action?listingId=422018236#listing=422018236",
  "price": "18890",
  "mpn": "2021 Toyota Camry SE FWD",
  "bodyType": "Sedan",
  "brand": "Toyota",
  "color": "Predawn Gray Mica",
  "model": "Camry",
  "fuelEfficiency": "33 MPG",
  "fuelType": "Gasoline",
  "driveWheelConfiguration": "Front-Wheel Drive",
  "primaryImage": "https://static.cargurus.com/images/forsale/2025/09/19/00/17/2021_toyota_camry-pic-6720801422722802888-1024x768.jpeg",
  "engine": "2.5L I4",
  "vehicleInteriorColor": "Black",
  "vehicleTransmission": "8-Speed Automatic",
  "vehicleModelDate": 2021,
  "availability": "InStock",
  "priceCurrency": "USD",
  "priceValidUntil": "2025-10-02T19:24:49.813Z",
  "description": "Used 2021 Toyota Camry SE FWD for sale - $18,890, 79,016 mi with Adaptive Cruise Control, Alloy Wheels, Bluetooth, Backup Camera, Android Auto, CarPlay",
  "condition": "UsedCondition",
  "inclusionType": "DEFAULT",
  "listingSource": "vAuto-1",
  "makeId": "m7",
  "modelId": "d292",
  "entityId": "t95569",
  "trimName": "SE FWD",
  "bodyTypeGroupId": "bg6",
  "salesStatus": "PAYING",
  "sortScore": 989,
  "mileage": 79016,
  "unitMileage": {
    "value": 79016,
    "unit": "MILES"
  },
  "normalizedExteriorColor": "GRAY",
  "expectedPrice": 20892,
  "expectedPriceString": "$20,892",
  "priceDifferential": 2002,
  "priceDifferentialString": "$2,002",
  "dealScore": 0.83223253,
  "daysOnMarket": 75,
  "dealRating": "GREAT_PRICE",
  "imvPrice": 20892,
  "pictureCount": 0,
  "sellerId": 1410440,
  "listingPartnerId": 52,
  "sellerType": "DEALER",
  "dealerName": "Nissan of Costa Mesa",
  "sellerCity": "Costa Mesa, CA",
  "sellerRegion": "CA",
  "sellerPostalCode": "92626",
  "distance": 41.081974,
  "googleStaticMapUrl": "https://www.google.com/maps/dir/?api=1&destination=Nissan+of+Costa+Mesa+2850+Harbor+Blvd%2CCosta+Mesa+CA%2C+92626%2CUS",
  "serviceProviderId": 64843,
  "isFranchiseDealer": true,
  "franchiseMake": "Nissan",
  "debugInfo": " / rank #: 0 / sellerId: 1410440 / spId: 64843 / Paid Dealer: true / active partners: 52",
  "serviceProviderName": "Nissan of Costa Mesa",
  "phoneNumber": "+1 714-930-1539",
  "phoneNumberString": "(714) 930-1539",
  "phoneNumberSMS": "+18883346545",
  "supportsSms": true,
  "buyingOption": "CONVERT",
  "localizedExteriorColor": "Predawn Gray Mica",
  "sellerRating": 4.2,
  "reviewCount": 66,
  "howToShop": "PICK_UP_ONLY",
  "dealerLogoUrl": "https://static.cargurus.com/images/site/2025/02/13/15/55/nissan_of_costa_mesa-pic-9119583813368691419-200x200.jpeg",
  "financeDto": {
    "financingEligibilityLookup": ["CHASE", "GLS", "WESTLAKE", "CAPITAL_ONE"]
  },
  "offset": 0,
  "cityFuelEconomy": {
    "value": 28,
    "unit": "MPG"
  },
  "highwayFuelEconomy": {
    "value": 39,
    "unit": "MPG"
  },
  "combinedFuelEconomy": {
    "value": 32.95,
    "unit": "MPG"
  },
  "localizedFuelEconomy": ["28.0", "MPG"],
  "evBatteryDto": {},
  "ncapOverallSafetyRating": "5",
  "stockNumber": "P488241",
  "itemType": "LISTING_USED_STANDARD"
}
```

### Additional fields you may see

- **deliveryPriceString**: Delivery or transfer fee shown as a formatted string
- **transferCost / transferCity / transferState / transferDistance**: Store transfer details when applicable
- **itemType**: Listing type identifier (e.g., `LISTING_USED_STANDARD`, `LISTING_NEW_STANDARD`)
- **financeDto.financingEligibilityLookup**: List of supported financing providers
- **expectedPrice / priceDifferential / dealScore / dealRating / imvPrice**: Price analysis metrics from CarGurus
- **normalizedExteriorColor / localizedExteriorColor**: Standardized and localized exterior color values
- **cityFuelEconomy / highwayFuelEconomy / combinedFuelEconomy / localizedFuelEconomy**: MPG values and localized display
- **ncapOverallSafetyRating**: NHTSA overall safety rating when available

## Notes and Limitations

- The actor relies on the structure of the CarGurus website. If the website structure changes, the actor may need to be updated
- Ensure you comply with the terms of service of cargurus.com when using this actor
- For large-scale scraping, use Apify's proxy services to avoid IP blocking

## Need to scrape other automotive websites

Check out our other automotive scrapers:

- [CARFAX Scraper](https://apify.com/lexis-solutions/carfax-com) - Extract vehicle listings from America's trusted vehicle history platform
- [Mobile.de Scraper](https://apify.com/lexis-solutions/mobile-de-auto-scraper) - Extract vehicle listings from Germany's largest vehicle marketplace

## Want something custom-built

This CarGurus Scraper doesn't exactly do what you need? You can always build your own! Lexis Solutions is a [certified Apify Partner](https://apify.com/partners/find). We can help you with custom solutions or data extraction projects.

Contact us over [Email](mailto:scraping@lexis.solutions) or [LinkedIn](https://www.linkedin.com/company/lexis-solutions)

## Support Our Work 💝

If you're happy with our work and scrapers, you're welcome to leave us a company review [here](https://apify.com/partners/find/lexis-solutions/review) and leave a review for the scrapers you're subscribed to. It will take you less than a minute but it will mean a lot to us!
