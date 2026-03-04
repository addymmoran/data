# Data Collection Process

## Exporting from Apple

1. Open Apple Health on iPhone
2. Select photo at top right 
3. Scroll to bottom and select "Export All Health Data"

![](./screenshots/apple/IMG_0134.PNG)
![](./screenshots/apple/IMG_0135.PNG)
![](./screenshots/apple/IMG_0136.PNG)

## Exporting from Oura

1. Go to https://membership.ouraring.com and sign in
2. Scroll to the bottom and select "Export data"
3. Select the "Request data" button and then wait for an email.

![](./screenshots/oura/Screenshot%202026-01-01%20at%2010.21.32 AM.png)
![](./screenshots/oura/Screenshot%202026-01-01%20at%2010.21.39 AM.png)


## Exporting from Garmin

I originally thought I could export the Garmin HR data by:

1. Going to garmin.com and signing in
2. Going to Profile and then "Export Your Data"
3. Selecting "Request Data Export"
4. Then waiting for an email

However, the data didn't include the raw data I needed. This export data is included in this repo [here](./garmin/) but I had to manually pull each day's HR using a curl like the following. This data is [here](./garmin_heartrate.csv)

```bash
curl 'https://connect.garmin.com/gc-api/wellness-service/wellness/dailyHeartRate?date=2025-12-12' \
-X 'GET' \
-H 'Accept: */*' \
-H 'Sec-Fetch-Site: same-origin' \
-H 'Cookie: notice_behavior=none; ...' \
-H 'Sec-Fetch-Dest: empty' \
-H 'Accept-Language: en-US,en;q=0.9' \
-H 'Sec-Fetch-Mode: cors' \
-H 'User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/18.6 Safari/605.1.15' \
-H 'Accept-Encoding: gzip, deflate, br' \
-H 'Referer: https://connect.garmin.com/modern/heart-rate/2025-12-12/0' \
-H 'Connect-Csrf-Token: 74f24ae4-1765-4dc9-900d-700afa0b869f' \
-H 'Priority: u=3, i'
```