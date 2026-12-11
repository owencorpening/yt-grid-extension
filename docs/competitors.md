# Search Grid and its alternatives

## Summary

The everyday alternative is YouTube's own search filters: after a search, the Filter button narrows results by type and other options, with nothing to install. Which upload-date options it offers today is unconfirmed; another extension's listing describes itself as restoring YouTube's "Last Hour" and "Sort by Upload Date" filters. The closest extension is YouTube Last Hour, Upload Date, View Count & Rating Filter, which adds many search filters but no grid, and whose listing says its upload-date filter is currently unavailable. ChannelSort shows a large grid with date ranges, but only within one channel's videos, and it needs your own YouTube API key. Search Grid wins on combining a sizeable grid of search results with a recency filter that also works on the home page, with no account or key. It loses on range: it has no sorting or other filters, and its recency filter only works with YouTube set to English.

## Feature comparison

| Feature | Search Grid [1] | YouTube search filters [2] | YouTube Last Hour, Upload Date, View Count & Rating Filter [3] | ChannelSort [4] |
| --- | --- | --- | --- | --- |
| Price | Free | Built in | Not stated | Free |
| Install needed | Yes, Chrome extension | No | Yes, Chrome extension | Yes, Chrome extension |
| Grid of results | Yes, you choose the card width | Not stated | Not stated | Yes, on a channel's Videos tab |
| Hides or filters by upload date | Yes, hides videos older than the days you pick | Unconfirmed | Listed, but its listing says the upload-date filter is currently unavailable | Yes: last week, month or year, or a custom range |
| Other filters or sorting | No | Yes, by type and more | Yes: type, duration, features; sort by upload date, view count or rating | Sorts by view count |
| Where it works | Search results; recency filter also on the home page | Search results | Search result pages only | A channel's Videos tab |
| Needs an API key or account | No | No | Not stated | Yes, a free YouTube Data API key |
| Language | Recency filter needs YouTube in English | Not stated | Not stated | Not stated |

## Sources

Checked dates are `YYYY-MM-DD`. Refresh at each minor release or every six months, whichever comes first.

1. Search Grid: [README.md](../README.md) and `manifest.json` in this repository, version 1.2.3, checked 2026-12-10
2. YouTube Help, advanced search filters: <https://support.google.com/youtube/answer/111997>, checked 2026-12-10; the page doesn't list the upload-date options
3. YouTube Last Hour, Upload Date, View Count & Rating Filter: <https://chromewebstore.google.com/detail/youtube-last-hour-upload/efmebofdaipacahapofpedhhjcjdbphn>, version 1.1.1, checked 2026-12-10
4. ChannelSort: <https://chromewebstore.google.com/detail/channelsort/hahopefeckeajcddinhbafbngcnbnkgc>, version 1.0, checked 2026-12-10
