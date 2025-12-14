# bookmrk.app

## Problem
People discover restaurants on instagram and tiktok; however, it can be difficult to find and organize them later in a structured way.

When it's time to pick a place, users scroll endlessly through their saved list trying to remember where to go. They are required to go through multiple videos to remember where they wanted to go.

Discovery is easy; retrieval is difficult.

## Solution
Bookmrk turns short form video posts into structured, searchable restaurant bookmarks.

Users share instagram and tiktok videos to the app and then the app:
- Extracts the restaurant and key details
- Enriches it with links to Google Maps, Yelp, etc
- Saves it in a structured way so users can find their own curated restaurant database (eg. based on distance, price, map location, etc)

## Functions

### lambda-processInstagramReel
1. Receive request
   - Lambda receives an Instagram Reel URL as input
   - URL is validated and normalized
2. Check for existing record
   - Generate a deterministic Reel ID from the URL
   - Query DynamoDB using the Reel ID
3. If record exists
   - Retrieve the stored extracted text
   - Return it immediately to the caller
4. If record does not exist
   - Scrape the Instagram Reel
   - Extract text from the video content
   - Store the extracted text in DynamoDB
   - Return result
5. Return the extracted text to the caller
