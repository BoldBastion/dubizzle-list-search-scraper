[Dubizzle List Search Scraper](https://apify.com/easyapi/dubizzle-list-search-scraper?fpr=data)

Efficiently scrape property listings from Dubizzle.com search results at scale. This actor extracts detailed information about properties listed on Dubizzle, including prices, locations, amenities, and property details.

## Features

- 🏠 Scrape property listings from Dubizzle search results
- 📊 Extract comprehensive information for each listing
- 🔢 Customizable maximum number of results
- 📄 Automatic pagination handling
- 🚀 Built with Puppeteer for robust web scraping

## Input Parameters

| Field | Type | Description |
| --- | --- | --- |
| `searchUrl` | String | The Dubizzle search URL to scrape (e.g., '[https://dubai.dubizzle.com/en/property-for-rent/commercial/office/](https://dubai.dubizzle.com/en/property-for-rent/commercial/office/)') |
| `maxResults` | Integer | Maximum number of listings to scrape (default: 100) |

## Output

The actor provides detailed data for each property listing, including:

- Title and URL
- Price
- Number of bedrooms and bathrooms
- Property size
- Location (coordinates and text description)
- Property type and purpose
- Furnishing status
- Completion status
- Property reference number
- Verification status
- Images
- Description
- Added and updated dates

## Limitations

- Respect Dubizzle's terms of service and robots.txt
- Be mindful of rate limiting and implement appropriate delays between requests
- The actor may need updates if Dubizzle's website structure changes

## Resources

- [Apify SDK documentation](https://docs.apify.com/sdk/js/)
- [Dubizzle website](https://dubai.dubizzle.com/)

Get valuable insights into the UAE property market with the Dubizzle List Search Scraper!

### Input Example

A full explanation of an input example in JSON.

```
{
  "maxResults": 100,
  "searchUrl": "https://dubai.dubizzle.com/en/property-for-rent/commercial/office/"
}
```

### Output sample

The results will be wrapped into a dataset which you can always find in the **Storage** tab. Here's an excerpt from the data you'd get if you apply the input parameters above:

And here is the same data but in JSON. You can choose in which format to download your data: JSON, JSONL, Excel spreadsheet, HTML table, CSV, or XML.

```
[
	{
		"property_info": [
			{
				"label": {
					"en": "Type",
					"ar": "نوع"
				},
				"value": {
					"en": "Office",
					"ar": "مكتب"
				},
				"id": "property_type"
			},
			{
				"label": {
					"en": "Purpose",
					"ar": "الغرض من البحث"
				},
				"value": {
					"en": "Rent",
					"ar": "للإيجار"
				},
				"id": "purpose"
			},
			{
				"label": {
					"en": "Furnishing",
					"ar": "مفروشة/ غير مفروشة"
				},
				"value": {
					"en": "Furnished",
					"ar": "مفروشة"
				},
				"id": "furnished"
			},
			{
				"label": {
					"en": "Updated",
					"ar": "محدث"
				},
				"value": {
					"en": "1728453149",
					"ar": "1728453149"
				},
				"id": "updated_at"
			}
		],
		"featured_listing": false,
		"city": {
			"id": 2,
			"name": {
				"en": "Dubai",
				"ar": "دبي"
			}
		},
		"has_tour_url": false,
		"_geoloc": {
			"lat": 55.276728,
			"lng": 25.185001
		},
		"building": {
			"id": 2252,
			"name": {
				"en": "Metropolis Tower",
				"ar": "برج ميتروبوليس"
			}
		},
		"agent": {
			"id": 2533,
			"logo": "https://dbz-images.dubizzle.com/profiles/property_agency/Best_Vision_small_logo.jpg?impolicy=agency",
			"name": {
				"en": "Best Vision Business Center L.L.C",
				"ar": "Best Vision Business Center L.L.C"
			}
		},
		"highlighted_ad": false,
		"payment_frequency": {
			"en": "Yearly",
			"ar": "سنويا"
		},
		"is_developer_listing": null,
		"description_short": " We provide fully furnished offices in the finest location in Business Bay near Dubai Mall and metro stations and with an amazing view of the Burj khalifa,&nbsp;landscape and water canal, office",
		"photos": [
			{
				"main": "https://dbz-images.dubizzle.com/images/2024/09/14/8c139590-2dc3-48bb-9add-43a133d3b5ca/6dfd322baf554c01b08ddd66214a9721-.jpg?impolicy=dpv",
				"thumb": "https://dbz-images.dubizzle.com/images/2024/09/14/8c139590-2dc3-48bb-9add-43a133d3b5ca/6dfd322baf554c01b08ddd66214a9721-.jpg?impolicy=carousel",
				"thumb_retina": "https://dbz-images.dubizzle.com/images/2024/09/14/8c139590-2dc3-48bb-9add-43a133d3b5ca/6dfd322baf554c01b08ddd66214a9721-.jpg?impolicy=lpv"
			},
			{
				"main": "https://dbz-images.dubizzle.com/images/2024/09/14/8c139590-2dc3-48bb-9add-43a133d3b5ca/b18c76b2699a4355972f3e68424585b4-.jpg?impolicy=dpv",
				"thumb": "https://dbz-images.dubizzle.com/images/2024/09/14/8c139590-2dc3-48bb-9add-43a133d3b5ca/b18c76b2699a4355972f3e68424585b4-.jpg?impolicy=carousel",
				"thumb_retina": "https://dbz-images.dubizzle.com/images/2024/09/14/8c139590-2dc3-48bb-9add-43a133d3b5ca/b18c76b2699a4355972f3e68424585b4-.jpg?impolicy=lpv"
			},
			{
				"main": "https://dbz-images.dubizzle.com/images/2024/09/14/8c139590-2dc3-48bb-9add-43a133d3b5ca/ec07d51d2fba4424ac87d3ac531103cb-.jpg?impolicy=dpv",
				"thumb": "https://dbz-images.dubizzle.com/images/2024/09/14/8c139590-2dc3-48bb-9add-43a133d3b5ca/ec07d51d2fba4424ac87d3ac531103cb-.jpg?impolicy=carousel",
				"thumb_retina": "https://dbz-images.dubizzle.com/images/2024/09/14/8c139590-2dc3-48bb-9add-43a133d3b5ca/ec07d51d2fba4424ac87d3ac531103cb-.jpg?impolicy=lpv"
			},
			{
				"main": "https://dbz-images.dubizzle.com/images/2024/09/14/8c139590-2dc3-48bb-9add-43a133d3b5ca/6c3f372105f34dc89735f8149feea3f7-.jpg?impolicy=dpv",
				"thumb": "https://dbz-images.dubizzle.com/images/2024/09/14/8c139590-2dc3-48bb-9add-43a133d3b5ca/6c3f372105f34dc89735f8149feea3f7-.jpg?impolicy=carousel",
				"thumb_retina": "https://dbz-images.dubizzle.com/images/2024/09/14/8c139590-2dc3-48bb-9add-43a133d3b5ca/6c3f372105f34dc89735f8149feea3f7-.jpg?impolicy=lpv"
			},
			{
				"main": "https://dbz-images.dubizzle.com/images/2024/09/14/8c139590-2dc3-48bb-9add-43a133d3b5ca/fe0c5da8001b4875888bfe4892145e67-.jpg?impolicy=dpv",
				"thumb": "https://dbz-images.dubizzle.com/images/2024/09/14/8c139590-2dc3-48bb-9add-43a133d3b5ca/fe0c5da8001b4875888bfe4892145e67-.jpg?impolicy=carousel",
				"thumb_retina": "https://dbz-images.dubizzle.com/images/2024/09/14/8c139590-2dc3-48bb-9add-43a133d3b5ca/fe0c5da8001b4875888bfe4892145e67-.jpg?impolicy=lpv"
			},
			{
				"main": "https://dbz-images.dubizzle.com/images/2024/09/14/8c139590-2dc3-48bb-9add-43a133d3b5ca/0a4e1509621844c8a05d9efb5ce06de2-.jpg?impolicy=dpv",
				"thumb": "https://dbz-images.dubizzle.com/images/2024/09/14/8c139590-2dc3-48bb-9add-43a133d3b5ca/0a4e1509621844c8a05d9efb5ce06de2-.jpg?impolicy=carousel",
				"thumb_retina": "https://dbz-images.dubizzle.com/images/2024/09/14/8c139590-2dc3-48bb-9add-43a133d3b5ca/0a4e1509621844c8a05d9efb5ce06de2-.jpg?impolicy=lpv"
			},
			{
				"main": "https://dbz-images.dubizzle.com/images/2024/09/14/8c139590-2dc3-48bb-9add-43a133d3b5ca/51b3aefb464849dd9599ff33ca29862f-.jpg?impolicy=dpv",
				"thumb": "https://dbz-images.dubizzle.com/images/2024/09/14/8c139590-2dc3-48bb-9add-43a133d3b5ca/51b3aefb464849dd9599ff33ca29862f-.jpg?impolicy=carousel",
				"thumb_retina": "https://dbz-images.dubizzle.com/images/2024/09/14/8c139590-2dc3-48bb-9add-43a133d3b5ca/51b3aefb464849dd9599ff33ca29862f-.jpg?impolicy=lpv"
			},
			{
				"main": "https://dbz-images.dubizzle.com/images/2024/09/14/8c139590-2dc3-48bb-9add-43a133d3b5ca/13d73d48815345ce96dbc0c62d6348d0-.jpg?impolicy=dpv",
				"thumb": "https://dbz-images.dubizzle.com/images/2024/09/14/8c139590-2dc3-48bb-9add-43a133d3b5ca/13d73d48815345ce96dbc0c62d6348d0-.jpg?impolicy=carousel",
				"thumb_retina": "https://dbz-images.dubizzle.com/images/2024/09/14/8c139590-2dc3-48bb-9add-43a133d3b5ca/13d73d48815345ce96dbc0c62d6348d0-.jpg?impolicy=lpv"
			},
			{
				"main": "https://dbz-images.dubizzle.com/images/2024/09/14/8c139590-2dc3-48bb-9add-43a133d3b5ca/705aafc429e4466d9be785b9fd88167c-.jpg?impolicy=dpv",
				"thumb": "https://dbz-images.dubizzle.com/images/2024/09/14/8c139590-2dc3-48bb-9add-43a133d3b5ca/705aafc429e4466d9be785b9fd88167c-.jpg?impolicy=carousel",
				"thumb_retina": "https://dbz-images.dubizzle.com/images/2024/09/14/8c139590-2dc3-48bb-9add-43a133d3b5ca/705aafc429e4466d9be785b9fd88167c-.jpg?impolicy=lpv"
			},
			{
				"main": "https://dbz-images.dubizzle.com/images/2024/09/14/8c139590-2dc3-48bb-9add-43a133d3b5ca/893426aa3e2b46189246aa4b079d6c56-.jpg?impolicy=dpv",
				"thumb": "https://dbz-images.dubizzle.com/images/2024/09/14/8c139590-2dc3-48bb-9add-43a133d3b5ca/893426aa3e2b46189246aa4b079d6c56-.jpg?impolicy=carousel",
				"thumb_retina": "https://dbz-images.dubizzle.com/images/2024/09/14/8c139590-2dc3-48bb-9add-43a133d3b5ca/893426aa3e2b46189246aa4b079d6c56-.jpg?impolicy=lpv"
			}
		],
		"neighborhoods": {
			"ids": [
				87
			],
			"name": {
				"en": [
					"Business Bay"
				],
				"ar": [
					"الخليج التجاري"
				]
			}
		},
		"listed_by": {
			"value": "AG",
			"en": "Agent",
			"ar": "الوسيط"
		},
		"added": 1728467549,
		"absolute_url": {
			"en": "https://dubai.dubizzle.com/property-for-rent/commercial/office/2024/5/14/price-starts-from-aed46-000-depends-on-the-2-446/",
			"ar": "https://dubai.dubizzle.com/property-for-rent/commercial/office/2024/5/14/price-starts-from-aed46-000-depends-on-the-2-446/"
		},
		"has_video_url": true,
		"name": {
			"en": "Price Starts from AED46,000 depends on  the size and design of the office. Well-Furnished Offices | Canal  Burj Khalifa View | Free Assistance",
			"ar": "Price Starts from AED46,000 depends on  the size and design of the office. Well-Furnished Offices | Canal  Burj Khalifa View | Free Assistance"
		},
		"price": 45999,
		"promoted": false,
		"category_id": 127,
		"size": 200,
		"agent_profile": {},
		"tour_url": "",
		"has_whatsapp_number": true,
		"can_chat": false,
		"completion_status": "completed",
		"id": 12098453,
		"short_url": "https://dubizzle.com/s/DholWV",
		"tour_360": null,
		"is_premium_ad": true,
		"video_url": "https://youtu.be/bSkLR4UOaFk",
		"categories": {
			"ids": [
				127,
				25
			],
			"name": {
				"en": [
					"Office",
					"Commercial"
				],
				"ar": [
					"مكتب للإيجار",
					"تجاري للإيجار"
				]
			},
			"slug": [
				"office",
				"commercial"
			],
			"slug_paths": [
				"property-for-rent/commercial/office",
				"property-for-rent/commercial"
			]
		},
		"property_reference": "Ref ID A1820385",
		"uuid": "5d6bc119-3cd7-4ac4-9781-65002a087f7e",
		"has_dld_history": false,
		"furnished": true,
		"has_sms_number": true,
		"is_verified": true,
		"photos_count": 18,
		"is_emirati_agent": false,
		"objectID": "item:4:2:127:12098453"
	},
    ...
]
```

## Related Actors

- 🏠 [Bayut List Search Scraper](https://apify.com/easyapi/bayut-list-search-scraper) - Extract property listings from Bayut.com with comprehensive details for UAE real estate market analysis.
- 🏠 [Realtor.com Scraper](https://apify.com/easyapi/realtor-com-scraper) - Scrape real estate listings with detailed property information for market research.
- 🏠 [Rightmove Property Search Scraper](https://apify.com/easyapi/rightmove-property-search-scraper) - Extract comprehensive property data from UK's leading property website.
- 🏠 [Funda.nl Scraper](https://apify.com/easyapi/funda-nl-scraper) - Scrape property listings from Netherlands' leading real estate platform.
- 🏠 [Trulia Property Scraper](https://apify.com/easyapi/trulia-property-scraper) - Extract detailed real estate listings including prices and agent information.
- 🏠 [VRBO Property Listing Scraper](https://apify.com/easyapi/vrbo-property-listing-scraper) - Scrape vacation rental properties with detailed amenities and pricing information.
- 🏠 [99acres.com Scraper](https://apify.com/easyapi/99acres-com-scraper) - Extract property listings from India's leading real estate portal.
- 🏠 [Housing.com Scraper](https://apify.com/easyapi/housing-com-scraper) - Scrape real estate listings with detailed property specifications and pricing.
- 🔍 [OLX Search Results Scraper](https://apify.com/easyapi/olx-search-results-scraper) - Extract product listings from OLX with comprehensive item details.
- 🔍 [Craigslist Search Results Scraper](https://apify.com/easyapi/craigslist-search-results-scraper) - Scrape classified listings with detailed item information and pricing.
- 🏠 [Land.com Listing Scraper](https://apify.com/easyapi/land-com-listing-scraper) - Extract land and property listings with detailed specifications.
- 🏠 [PropertyFinder Agent Scraper](https://apify.com/easyapi/propertyfinder-agent-scraper) - Scrape real estate agent profiles and listings from UAE's property platform.
- 🏠 [Realtor.com Agent Scraper](https://apify.com/easyapi/realtor-com-agent-scraper) - Extract detailed real estate agent profiles and performance metrics.
- 🔍 [Avito Search Results Scraper](https://apify.com/easyapi/avito-search-results-scraper) - Scrape classified listings from Morocco's premier marketplace.
- 🏨 [Hotels.com Scraper](https://apify.com/easyapi/hotels-com-scraper) - Extract detailed hotel listings including prices, ratings and amenities.