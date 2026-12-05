# Arabian Clock Global — technical contact

This public repository is the technical contact point for the **Arabian Clock Global** web app
(Cloudflare Worker `arabian-clock-global`, private beta).

## For MET Norway (api.met.no)

The app requests weather data from the MET Norway Locationforecast 2.0 API (`compact`) through its own server, with the
User-Agent:

```
ArabianClockGlobal/8.1 github.com/mohamad-012345/arabian-clock-contact
```

If there is any problem with our traffic, please **open an issue in this repository**
(“Issues” → “New issue”). The maintainer is notified by GitHub and will respond.

How the app uses the API:
- coordinates rounded to 0.1° (about 11 km);
- one server-side cache entry per 0.1° cell, kept at least 3 hours or until `Expires`, whichever is later;
- `If-Modified-Since` with the last `Last-Modified`; a 304 response re-uses the cached data;
- on 429 or errors the last valid data is served (marked as stale) instead of retrying;
- attribution in the app: “The Norwegian Meteorological Institute (MET Norway)” with a link to CC BY 4.0, noting that the data is condensed and converted.

## للتواصل بالعربية

هذا المستودع العام هو وسيلة التواصل التقنية لتطبيق «الساعة العربية العالمية».
للإبلاغ عن أي مشكلة افتح بلاغاً في قسم **Issues**. لا يُطلب أي بيانات شخصية.
