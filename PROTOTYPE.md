## Api
  Search： [search](https://stockx.com/api/browse?_search=supreme&dataType=product) <br>
  <p>This search function returns a list of result based on search criteria. Search criteria can be one or more words that contains in the name of product brand or series.</p>
  <p>After search result return, it will display as grid. You can click pictures to navigate to product detail web page, which contains the product's title, large image and description. If there are no further information. It will display no description.</p>

### Example Query
[search with word "air jordan 1"](https://stockx.com/api/browse?_search=airjordan1&dataType=product)
<p>This should return a list of products that contain "air jordan 1" in its name</p>
<br>
{
Pagination: {},
Facets: {},
Products: [
{
id: "a234b655-7326-4b6b-9ccf-2f2d760d4a94",
uuid: "a234b655-7326-4b6b-9ccf-2f2d760d4a94",
brand: "Jordan",
breadcrumbs: [ ],
category: "Air Jordan One",
charityCondition: 0,
childId: null,
colorway: "White/White-Wolf Grey",
condition: "New",
countryOfManufacture: null,
dataType: "product",
description: null,
hidden: false,
ipoDate: null,
minimumBid: 25,
gender: "child",
doppelgangers: [ ],
media: {
imageUrl: "https://stockx.imgix.net/Nike-Air-Air-Jordan-I-1-Mid-White-GS.jpg?fit=fill&bg=FFFFFF&w=700&h=500&auto=format,compress&trim=color&q=90&dpr=2&updated_at=1561744929",
smallImageUrl: "https://stockx.imgix.net/Nike-Air-Air-Jordan-I-1-Mid-White-GS.jpg?fit=fill&bg=FFFFFF&w=300&h=214&auto=format,compress&trim=color&q=90&dpr=2&updated_at=1561744929",
thumbUrl: "https://stockx.imgix.net/Nike-Air-Air-Jordan-I-1-Mid-White-GS.jpg?fit=fill&bg=FFFFFF&w=140&h=100&auto=format,compress&trim=color&q=90&dpr=2&updated_at=1561744929",
gallery: [ ],
hidden: false
},
name: "White (GS)",
productCategory: "sneakers",
releaseDate: null,
releaseTime: null,
belowRetail: true,
retailPrice: 160,
shoe: "Jordan 1 Mid",
shortDescription: "Air-Jordan1-Mid-White-GS",
styleId: "554725-112",
tickerSymbol: "AJ1M-WWG",
title: "Jordan 1 Mid White (GS)",
traits: [
{
filterable: true,
highlight: true,
name: "Style",
value: "554725-112",
visible: true
},
{
filterable: false,
highlight: true,
name: "Colorway",
value: "White/White-Wolf Grey",
visible: true
},
{
filterable: true,
format: "currency",
highlight: false,
name: "Retail Price",
value: 160,
visible: true
}
],
type: 0,
urlKey: "air-jordan1-mid-white-gs",
year: null,
shoeSize: null,
market: {},
_tags: [],
lock_selling: false,
selling_countries: [],
buying_countries: [],
objectID: "a234b655-7326-4b6b-9ccf-2f2d760d4a94"
},
{},
{},
{
id: "8fd4c156-a1c7-4844-8a56-df222082de02",
uuid: "8fd4c156-a1c7-4844-8a56-df222082de02",
brand: "Jordan",
breadcrumbs: [ ],
category: "Air Jordan One",
charityCondition: 0,
childId: null,
colorway: "Sport Red/Sport Red-Gym Royal-White",
condition: "New",
countryOfManufacture: null,
dataType: "product",
description: null,
hidden: false,
ipoDate: null,
minimumBid: 25,
gender: "child",
doppelgangers: [ ],
media: {
imageUrl: "https://stockx.imgix.net/Nike-Air-Air-Jordan-I-1-Flight-Sport-Red-GS.jpg?fit=fill&bg=FFFFFF&w=700&h=500&auto=format,compress&trim=color&q=90&dpr=2&updated_at=1561744928",
smallImageUrl: "https://stockx.imgix.net/Nike-Air-Air-Jordan-I-1-Flight-Sport-Red-GS.jpg?fit=fill&bg=FFFFFF&w=300&h=214&auto=format,compress&trim=color&q=90&dpr=2&updated_at=1561744928",
thumbUrl: "https://stockx.imgix.net/Nike-Air-Air-Jordan-I-1-Flight-Sport-Red-GS.jpg?fit=fill&bg=FFFFFF&w=140&h=100&auto=format,compress&trim=color&q=90&dpr=2&updated_at=1561744928",
gallery: [ ],
hidden: false
},
name: "Sport Red (GS)",
productCategory: "sneakers",
releaseDate: null,
releaseTime: null,
belowRetail: true,
retailPrice: 75,
shoe: "Jordan 1 Flight",
shortDescription: "Air-Jordan1-Flight-Sport-Red-GS",
styleId: "374452-607",
tickerSymbol: "AJ1F-SRSRR",
title: "Jordan 1 Flight Sport Red (GS)",
traits: [
{
name: "Style",
value: "374452-607",
filterable: true,
visible: true,
highlight: true
},
{
name: "Colorway",
value: "Sport Red/Sport Red-Gym Royal-White",
filterable: false,
visible: true,
highlight: true
},
{
name: "Retail Price",
value: 75,
filterable: true,
visible: true,
highlight: false,
format: "currency"
}
],
type: 0,
urlKey: "air-jordan1-flight-sport-red-gs",
year: null,
shoeSize: null,
## Heroku
https://webdev-su19-project-react.herokuapp.com/