# EgyRail Legal

This repository publishes the standalone legal pages for EgyRail Tracker (`com.traintracker.egypt`).

- Privacy Policy: `/privacy/`
- Data Deletion: `/delete-account/`
- Support: `pharaohstream84@gmail.com`

## Audited product boundary

The wording is based on the audited Android production bundle and current backend implementation as of September 1, 2026:

- no server-side user account creation or authentication;
- no server-side account-deletion implementation;
- an in-app action clears saved local trips only;
- Android storage controls or uninstall remove app-local data;
- foreground approximate and precise location permissions are declared;
- no background-location permission is declared;
- public telemetry contribution is disabled and the production endpoint is blank;
- no advertising SDK, Advertising ID permission, analytics SDK, or crash-reporting SDK is present in the audited production bundle;
- no production telemetry-retention duration or automatic cleanup is claimed.

Google Play's account-deletion requirement applies to apps that let users create accounts. The audited current version does not create accounts. The external deletion page remains available to explain data deletion accurately and to satisfy the existing Play Console URL field without inventing an account system.

## Privacy fact matrix

| Data or permission | Used now | Collected | Sent off device | Optional | Purpose and storage | Deletion |
| --- | --- | --- | --- | --- | --- | --- |
| Approximate/precise location permissions | Declared; live contribution unavailable | No production contribution collection | No | Yes | Prepared foreground contribution boundary | Revoke permission; clear app storage |
| Background location | No | No | No | Not applicable | Permission absent | Not applicable |
| Telemetry observations | Infrastructure present but disabled | No production observations | No | Yes | Local queue structures may exist but the production endpoint is blank | Clear app storage |
| Server-side account data | No | No | No | Not applicable | No account system | No server account exists |
| Name, email, profile, or password | No | No | No | Not applicable | No authentication | No account data exists |
| Device or Advertising ID | No | No | No | Not applicable | AD_ID permission and ad SDK absent | Not applicable |
| Search queries | Used locally | Processed locally | No | User initiated | Filters local timetable data | Clear app storage |
| Timetable/catalog data | Yes | Bundled or locally stored | No app-user data transmission | Not applicable | Local Room database | Clear app storage or uninstall |
| Favorites and preferences | Yes | Stored locally | No | User controlled | DataStore/SharedPreferences | Clear app storage or uninstall |
| Saved trip history | Yes | Stored locally | No | User controlled | Local Room database | In-app clear action, clear storage, or uninstall |
| Analytics/crash diagnostics | No SDK present | No app analytics collection | No | Not applicable | No analytics/crash SDK | Not applicable |

## Publishing

The site is intentionally static: no cookies, analytics, advertising, external JavaScript, or third-party assets.
