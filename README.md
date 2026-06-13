[Digikala Product Reviews Spider](https://apify.com/getdataforme/digikala-product-reviews-spider?fpr=data)

The Digikala Product Reviews Spider is a powerful Apify Actor designed to scrape and extract detailed product reviews from Digikala, Iran's leading e-commerce platform. It enables users to gather authentic customer feedback, ratings, and comments from specific product pages, providing valuable insights for market analysis and decision-making. This tool streamlines data collection, saving time and effort compared to manual browsing.

## Features

- **Efficient Scraping**: Quickly extracts reviews from multiple Digikala product URLs with high-speed performance.
- **Comprehensive Data Extraction**: Captures key details including reviewer names, ratings, comments, and timestamps.
- **Reliable and Scalable**: Handles large volumes of data with built-in error handling and retry mechanisms.
- **Flexible Input**: Accepts multiple URLs for batch processing, ideal for analyzing several products at once.
- **High-Quality Output**: Delivers clean, structured JSON data ready for analysis or export.
- **User-Friendly**: Easy to configure and run via the Apify platform, with no coding required.
- **Privacy-Compliant**: Respects website terms and focuses on publicly available review data.

## Input Parameters

| Parameter | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| Urls | array | Yes (at least 1) | An array of URLs pointing to Digikala product pages from which to scrape reviews. Each URL must be a valid HTTP/HTTPS link. | ["[https://www.digikala.com/product/dkp-14794189/%DA%AF%D9%88%D8%B4%DB%8C-%D9%85%D9%88%D8%A8%D8%A7%DB%8C%D9%84-%D8%B1%DB%8C%D9%84%D9%85%DB%8C-%D9%85%D8%AF%D9%84-note-50-%D8%AF%D9%88-%D8%B3%DB%8C%D9%85-%DA%A9%D8%A7%D8%B1%D8%AA-%D8%B8%D8%B1%D9%81%DB%8C%D8%AA-128-%DA%AF%DB%8C%DA%AF%D8%A7%D8%A8%D8%A7%DB%8C%D8%AA-%D9%88-%D8%B1%D9%85-4-%DA%AF%DB%8C%DA%AF%D8%A7%D8%A8%D8%A7%DB%8C%D8%AA/?bCode=199714](https://www.digikala.com/product/dkp-14794189/%DA%AF%D9%88%D8%B4%DB%8C-%D9%85%D9%88%D8%A8%D8%A7%DB%8C%D9%84-%D8%B1%DB%8C%D9%84%D9%85%DB%8C-%D9%85%D8%AF%D9%84-note-50-%D8%AF%D9%88-%D8%B3%DB%8C%D9%85-%DA%A9%D8%A7%D8%B1%D8%AA-%D8%B8%D8%B1%D9%81%DB%8C%D8%AA-128-%DA%AF%DB%8C%DA%AF%D8%A7%D8%A8%D8%A7%DB%8C%D8%AA-%D9%88-%D8%B1%D9%85-4-%DA%AF%DB%8C%DA%AF%D8%A7%D8%A8%D8%A7%DB%8C%D8%AA/?bCode=199714)"] |

## Example Usage

To run the Actor, provide input in JSON format. Here's an example:

```
{
  "Urls": [
    "https://www.digikala.com/product/dkp-14794189/%DA%AF%D9%88%D8%B4%DB%8C-%D9%85%D9%88%D8%A8%D8%A7%DB%8C%D9%84-%D8%B1%DB%8C%D9%84%D9%85%DB%8C-%D9%85%D8%AF%D9%84-note-50-%D8%AF%D9%88-%D8%B3%DB%8C%D9%85-%DA%A9%D8%A7%D8%B1%D8%AA-%D8%B8%D8%B1%D9%81%DB%8C%D8%AA-128-%DA%AF%DB%8C%DA%AF%D8%A7%D8%A8%D8%A7%DB%8C%D8%AA-%D9%88-%D8%B1%D9%85-4-%DA%AF%DB%8C%DA%AF%D8%A7%D8%A8%D8%A7%DB%8C%D8%AA/?bCode=199714"
  ]
}
```

Example output (in JSON format):

```
[
  {
    "productUrl": "https://www.digikala.com/product/dkp-14794189/...",
    "reviewerName": "John Doe",
    "rating": 4,
    "comment": "Great phone, fast delivery!",
    "date": "2023-10-01",
    "helpfulVotes": 5
  },
  {
    "productUrl": "https://www.digikala.com/product/dkp-14794189/...",
    "reviewerName": "Jane Smith",
    "rating": 5,
    "comment": "Excellent quality and battery life.",
    "date": "2023-09-28",
    "helpfulVotes": 3
  }
]
```

## Use Cases

- **Market Research**: Analyze customer sentiment and trends for product development.
- **Competitive Intelligence**: Compare reviews across similar products to identify strengths and weaknesses.
- **Price Monitoring**: Track feedback related to pricing and value for money.
- **Content Aggregation**: Collect reviews for blogs, reports, or social media content.
- **Academic Research**: Gather data for studies on consumer behavior in e-commerce.
- **Business Automation**: Automate review collection for dashboards or alerts on new feedback.

## Installation and Usage

1. Search for "Digikala Product Reviews Spider" in the Apify Store
2. Click "Try for free" or "Run"
3. Configure input parameters
4. Click "Start" to begin extraction
5. Monitor progress in the log
6. Export results in your preferred format (JSON, CSV, Excel)

## Output Format

The Actor outputs an array of JSON objects, each representing a single review. Key fields include:

- `productUrl`: The URL of the product page.
- `reviewerName`: The name of the reviewer (if available).
- `rating`: A numerical rating (e.g., 1-5 stars).
- `comment`: The full text of the review.
- `date`: The date the review was posted.
- `helpfulVotes`: Number of helpful votes (if applicable).

Data is structured for easy parsing and integration into tools like Excel or databases.

## Support

For custom/simplified outputs or bug reports, please contact:

- Email: [support@getdataforme.com](mailto:support@getdataforme.com)
- Subject line: "custom support"
- Contact form: [https://getdataforme.com/contact/](https://getdataforme.com/contact/)

We're here to help you get the most out of this Actor!