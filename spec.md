# Alpha Cricket Live

## Current State
- Admin panel has 2 tabs: Registrations (view only) and Tournaments (add/delete)
- Live stream URL is hardcoded in App.tsx
- Videos list (6 YouTube videos) is hardcoded in App.tsx
- Contact info (Azmaan, +91 7081170030) is hardcoded
- Brand Ambassador (Shoaib Shaikh, Instagram link) is hardcoded
- Site tagline is hardcoded
- All data is managed only via code changes

## Requested Changes (Diff)

### Add
- Admin panel tab: **Live Stream** — field to update the YouTube live stream URL (stored in localStorage, read by main app)
- Admin panel tab: **Videos** — add/remove YouTube video URLs shown in the Videos section
- Admin panel tab: **Site Settings** — edit contact name, contact phone, YouTube channel handle, site tagline, brand ambassador name and Instagram link

### Modify
- Main app reads live stream URL from localStorage (fallback to default hardcoded value)
- Main app reads videos list from localStorage (fallback to default list)
- Main app reads site settings (contact, tagline, ambassador) from localStorage (fallback to defaults)
- Admin panel now has 5 tabs total: Registrations, Tournaments, Live Stream, Videos, Site Settings

### Remove
- Nothing removed

## Implementation Plan
1. Add localStorage hooks: `useLiveStream()`, `useVideos()`, `useSiteSettings()`
2. In main App, replace hardcoded LIVE_VIDEO_ID with value from useLiveStream()
3. In main App, replace hardcoded CHANNEL_VIDEOS with value from useVideos()
4. In main App, replace hardcoded contact/tagline/ambassador with values from useSiteSettings()
5. In AdminDashboard, add 3 new tabs:
   - Live Stream tab: input for YouTube URL + save button
   - Videos tab: list of current videos with delete buttons + add new video URL input
   - Site Settings tab: form fields for contact name, phone, YouTube handle, tagline, ambassador name, Instagram link
6. All changes persist in localStorage and instantly reflected on public site
