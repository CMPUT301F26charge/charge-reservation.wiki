### 01. UserProfile

**Class:** `UserProfile`

**Purpose:** Store the user's profile details, settings, and roles.

| Responsibilities | Collaborators |
| --- | --- |
| Use a profile ID for the current app installation without requiring a username or password. | `ProfileController` |
| Store and validate contact information, the optional profile image ID, and notification settings. | `ProfileController`, `ImageRecord` |
| Store entrant, owner, and admin permissions. Record when owner privileges are removed. | `ProfileController`, `AdminController` |
| Delete personal profile details when the profile is removed. Keep its ID and a 'Deleted user' label for history. The deleted identity cannot open old reservations, messages, or notifications. | `RemovalService`, `AppRepository` |

### 02. Campsite

**Class:** `Campsite`

**Purpose:** Store the details of one campsite.

| Responsibilities | Collaborators |
| --- | --- |
| Store the campsite details, map location, owner, and available dates. | `CampsiteController`, `UserProfile`, `ImageRecord` |
| Validate required fields, guest capacity, map coordinates, price, and available dates before saving. Guest capacity must be above zero. | `CampsiteController` |
| Provide the campsite rules and cancellation policy for the details screen and reservation confirmation. | `CampsiteController`, `ReservationController` |
| Keep the campsite ID after removal and mark the listing 'Removed'. Old QR codes must show it as unavailable, while past reservations still identify the campsite. | `RemovalService`, `QRCodeService`, `Reservation` |
| Provide the campsite's average rating or indicate that it has no ratings. | `CampsiteController`, `Rating` |

### 03. Lottery

**Class:** `Lottery`

**Purpose:** Store one lottery's settings and included campsites.

| Responsibilities | Collaborators |
| --- | --- |
| Store the owner and included campsites. Do not allow the same campsite to be included twice. | `LotteryController`, `Campsite` |
| Store and validate the registration period, booking period, winner count, and optional waitlist capacity. | `LotteryController` |
| Check whether registration is open using server time. Check that the chosen stay is inside the booking period. | `LotteryController`, `LotteryDrawService`, `ReservationController` |
| Mark the draw as completed. Block changes to its saved result or the booking options offered to winners. | `LotteryController`, `LotteryDrawService` |
| Use one booking period for all included campsites. Keep each campsite's own available dates. | `ReservationController`, `Campsite` |

### 04. LotteryEntry

**Class:** `LotteryEntry`

**Purpose:** Track an entrant's waitlist entry, draw result, and invitation to book.

| Responsibilities | Collaborators |
| --- | --- |
| Keep one entry per entrant in each lottery. Repeated join attempts must not add another entry. | `LotteryController`, `UserProfile`, `Lottery` |
| Track whether the entrant is waiting, withdrawn, not selected, or invited after the draw. | `LotteryController`, `LotteryDrawService` |
| An unused invitation can be declined or used for one booking. Mark it used only after the booking succeeds. | `LotteryController`, `ReservationController` |
| Keep the lottery result visible in the app even when notifications are disabled. | `LotteryController`, `CommunicationController` |
| Withdraw the entry or cancel its unused invitation when the entrant's profile is deleted. Also apply this when removal leaves the lottery with no active campsite listings. | `RemovalService` |

### 05. Reservation

**Class:** `Reservation`

**Purpose:** Store one reservation, including its campsite, dates, and status.

| Responsibilities | Collaborators |
| --- | --- |
| Store the entrant, campsite, winning invitation, and valid check-in/check-out dates. | `ReservationController`, `UserProfile`, `Campsite`, `LotteryEntry` |
| Store whether the reservation is confirmed, cancelled, or rejected. A confirmed stay is active until check-out, then completed. | `ReservationController` |
| Save the exact rules and policies the entrant confirmed reading when booking. | `ReservationController`, `Campsite` |
| Keep the original stay details, final status, and cancellation or rejection time for history and CSV downloads. | `ReservationController`, `ReservationExporter` |
| Keep campsite and profile IDs in saved reservations after either record is removed. Add a 'Removed campsite' or 'Deleted user' label where needed. | `RemovalService`, `AppRepository` |

### 06. NotificationRecord

**Class:** `NotificationRecord`

**Purpose:** Store a notification's message, recipients, and sending status.

| Responsibilities | Collaborators |
| --- | --- |
| Save the notification text and the lottery or reservation it refers to. Include lottery results, owner notices, and rejection/removal notices. | `CommunicationController`, `Lottery`, `Reservation` |
| Save the sender and the user or group receiving the notification. | `CommunicationController`, `UserProfile` |
| Record 'Sent', 'Failed', or 'Skipped because notifications are disabled'. Do not track whether it was read. | `CommunicationController` |
| Provide the owner's sent-notification history and admin logs. Keep sender, recipient, and lottery/reservation IDs when related records are removed. | `CommunicationController`, `AdminController` |

### 07. ReservationMessage

**Class:** `ReservationMessage`

**Purpose:** Store a one way message from a campsite owner to the entrant on a reservation.

| Responsibilities | Collaborators |
| --- | --- |
| Save the message text, sender, recipient, reservation, campsite, and time. Reject empty messages. | `CommunicationController`, `Reservation`, `UserProfile` |
| Make the saved message available to its intended entrant in the app. | `CommunicationController` |
| Keep the full message for admin review, including IDs for the sender, recipient, reservation, and campsite after removal. | `AdminController`, `AppRepository` |

### 08. Rating

**Class:** `Rating`

**Purpose:** Store an entrant's current rating for a campsite.

| Responsibilities | Collaborators |
| --- | --- |
| Validate and store a whole number rating from 1 to 5. | `CampsiteController` |
| Allow one rating per entrant for each campsite. A new rating updates their existing rating. | `CampsiteController`, `UserProfile`, `Campsite` |
| Use saved ratings to calculate the campsite's average. Only save a rating after confirming that the entrant completed a stay. | `CampsiteController`, `Reservation` |

### 09. ImageRecord

**Class:** `ImageRecord`

**Purpose:** Store information about an uploaded image and the profile or campsite it belongs to.

| Responsibilities | Collaborators |
| --- | --- |
| Record the uploaded image, who uploaded it, and the profile or campsite it belongs to. | `ImageService`, `UserProfile`, `Campsite` |
| Store the image's file location and whether it is available or removed. This lets the app load it or show a placeholder. | `ImageService` |
| Provide image details for the admin's image list. Removing an image must not delete its campsite or profile. | `AdminController`, `ImageService` |

### 10. ProfileController

**Class:** `ProfileController`

**Purpose:** Manage profiles, device identification, and app settings.

| Responsibilities | Collaborators |
| --- | --- |
| Reuse the current installation's profile, or create one if needed. Never restore a deleted profile. | `UserProfile`, `AppRepository` |
| Load, validate, and save profile edits, including replacement of the optional profile image. | `UserProfile`, `ImageService`, `AppRepository` |
| Save notification settings and display the app policy and guidelines in settings. | `UserProfile`, `AppRepository` |
| After confirmation, use `RemovalService` to delete the profile, withdraw waiting entries, and cancel unused invitations and upcoming reservations. Also make any owned campsites/lotteries unavailable and cancel their upcoming reservations. | `RemovalService` |
| Show the options allowed by the profile's entrant, owner, or admin permissions. | `UserProfile`, `AdminController` |

### 11. CampsiteController

**Class:** `CampsiteController`

**Purpose:** Manage campsite registration, search, details, updates, and ratings.

| Responsibilities | Collaborators |
| --- | --- |
| Validate campsite details before saving a new listing or an update. Keep its existing ID, QR code link, and reservations when updating. | `Campsite`, `UserProfile`, `ImageService`, `AppRepository` |
| Ignore letter case when searching campsite names and locations. Apply guest-count and date filters together. All requested nights must be available. | `Campsite`, `ReservationController`, `AppRepository` |
| Provide search results, the owner's listings, and campsite details, including summaries, map locations, and images. Show clear messages for empty results or errors. | `Campsite`, `Lottery`, `ImageService`, `AppRepository` |
| Recheck listing status before opening saved details or a QR link. Hide unavailable listings. | `Campsite`, `AppRepository` |
| Check that the entrant completed a stay before saving or updating their campsite rating, then update the displayed average. | `Rating`, `Reservation`, `AppRepository` |

### 12. LotteryController

**Class:** `LotteryController`

**Purpose:** Manage lottery settings, waitlist entries, and winning invitations.

| Responsibilities | Collaborators |
| --- | --- |
| Let owners create or update their own lotteries after validating campsites, periods, winner count, and optional waitlist capacity. Reject edits that would change a completed draw's result. | `Lottery`, `Campsite`, `UserProfile`, `AppRepository` |
| Join using the lottery ID shown for the selected campsite. Check registration and capacity, and prevent duplicate entries even when several campsites share the lottery. | `Lottery`, `LotteryEntry`, `AppRepository` |
| Let entrants leave a waiting list and update its count. If the entrant already has an unused winning invitation, offer to decline it instead. | `LotteryEntry`, `Lottery`, `AppRepository` |
| Show the owner's entrant list, including profile details and selection status. The count must match the listed entrants. | `LotteryEntry`, `UserProfile`, `AppRepository` |
| Show saved lottery results and let a winner decline an unused invitation. | `LotteryEntry`, `AppRepository` |

### 13. ReservationController

**Class:** `ReservationController`

**Purpose:** Handle bookings, reservation changes, lists, and available dates.

| Responsibilities | Collaborators |
| --- | --- |
| Find available nights within the lottery booking period. Leave out nights already reserved by confirmed bookings. | `Campsite`, `Lottery`, `Reservation`, `AppRepository` |
| Before booking, check that the invitation is unused, the campsite is in the lottery, and the stay dates are valid. Require the entrant to confirm reading the displayed rules for this booking. | `UserProfile`, `LotteryEntry`, `Lottery`, `Campsite` |
| Save the reservation and mark its invitation used in the same operation. If two bookings request overlapping nights at the same campsite, accept only one and show updated availability. | `Reservation`, `LotteryEntry`, `AppRepository` |
| Provide booking confirmations, reservation details, filtered entrant/owner reservation lists, and the owner's calendar of booked dates. | `Reservation`, `Campsite`, `AppRepository` |
| Allow cancellation or rejection only when the user has permission and the reservation is upcoming. Free the reserved nights, keep the cancellation/rejection record, and send required notifications. | `Reservation`, `UserProfile`, `CommunicationController`, `AppRepository` |
| Provide an entrant's own reservation or cancellation details for CSV download. | `ReservationExporter`, `Reservation`, `UserProfile` |

### 14. CommunicationController

**Class:** `CommunicationController`

**Purpose:** Send notifications and owner messages, and keep their history.

| Responsibilities | Collaborators |
| --- | --- |
| After saving a draw result, reservation change, or removal, save the notification text, recipients, and related lottery/reservation. | `NotificationRecord`, `LotteryEntry`, `Reservation`, `AppRepository` |
| Check notification settings before sending. Record sent, failed, or skipped sends. Turning notifications back on must not resend old notices. | `UserProfile`, `NotificationRecord`, `AppRepository` |
| Allow an authorized owner to notify current entrants in their lottery, excluding withdrawn and unrelated users. | `Lottery`, `LotteryEntry`, `UserProfile`, `NotificationRecord` |
| Save a nonempty message from the owner to the entrant on an active reservation at their campsite. Messages go from owner to entrant only. | `ReservationMessage`, `Reservation`, `UserProfile`, `AppRepository` |
| Show owners their sent-notification history and authorized admins the notification/message logs. Keep related IDs when records are removed. | `NotificationRecord`, `ReservationMessage`, `AdminController`, `AppRepository` |

### 15. AdminController

**Class:** `AdminController`

**Purpose:** Handle admin lists, logs, and removal actions.

| Responsibilities | Collaborators |
| --- | --- |
| Require admin permission for every admin action. Show admin tools in the same profile's menu or settings. | `UserProfile`, `ProfileController` |
| Provide lists and details of registered campsites, profiles and their roles, and uploaded images. | `Campsite`, `UserProfile`, `ImageService`, `AppRepository` |
| Show what will be affected before removal and ask the admin to confirm. Handle campsite removal, profile removal, and removal of owner privileges. Make no changes if the admin cancels. | `RemovalService` |
| Remove only the selected image, keeping the profile or campsite it belongs to. Show an error if removal fails. | `ImageService` |
| Provide admin access to complete notification and owner message logs, with clear labels for removed records. | `CommunicationController`, `NotificationRecord`, `ReservationMessage` |

### 16. LotteryDrawService

**Class:** `LotteryDrawService`

**Purpose:** Automatically draw lottery winners after registration ends, even when the app is closed.

| Responsibilities | Collaborators |
| --- | --- |
| Use server time to start the draw after registration ends. Run on the server even when all apps are closed. | `Lottery`, `AppRepository` |
| Give each eligible waiting entrant an equal chance. Randomly choose the saved number of winners without selecting anyone twice. If fewer entrants are eligible, choose all of them. An empty waitlist produces no winners. | `Lottery`, `LotteryEntry` |
| Save the winners and non-winners and mark the draw complete. Repeated or simultaneous attempts must use the saved result. Do not draw again after completion. | `Lottery`, `LotteryEntry`, `AppRepository` |
| Request result notifications only after saving the draw. Reuse the same notification record on retry to prevent duplicate notices. | `CommunicationController`, `NotificationRecord` |

### 17. RemovalService

**Class:** `RemovalService`

**Purpose:** Handle the changes needed after removing a campsite, profile, or owner's privileges.

| Responsibilities | Collaborators |
| --- | --- |
| Remove a campsite from search and booking choices. Cancel its upcoming reservations. Stop entries in any affected lottery with no active campsites left. | `Campsite`, `Lottery`, `Reservation`, `AppRepository` |
| Delete the profile's personal details. Withdraw its waiting entries and cancel unused invitations and upcoming reservations. Block the deleted identity from old messages, notifications, and reservations. If it owns campsites, make their listings/lotteries unavailable and cancel upcoming customer reservations. | `UserProfile`, `LotteryEntry`, `Campsite`, `Lottery`, `Reservation`, `AppRepository` |
| Remove owner permissions while keeping the entrant role. Make the owner's listings/lotteries unavailable and cancel upcoming customer reservations. | `UserProfile`, `Campsite`, `Lottery`, `Reservation` |
| Keep only the IDs, statuses, reasons, and notification/message content needed for reservation history and admin logs. | `Reservation`, `NotificationRecord`, `ReservationMessage`, `AppRepository` |
| Save the removal result. Notify affected entrants when required and when their notifications are enabled. | `CommunicationController`, `AppRepository` |

### 18. ImageService

**Class:** `ImageService`

**Purpose:** Handle uploading, loading, replacing, browsing, and removing profile and campsite images.

| Responsibilities | Collaborators |
| --- | --- |
| Upload an optional profile or promotional image and link it to the correct profile or campsite. | `ImageRecord`, `UserProfile`, `Campsite`, `AppRepository` |
| Update the image only after the upload succeeds. If it fails, keep the existing image and its profile/campsite unchanged. | `ImageRecord`, `AppRepository` |
| Load an available image or tell the app to show a placeholder if the image is missing, removed, or cannot be loaded. | `ImageRecord` |
| Let an authorized admin browse uploaded images and remove an image without removing its related profile or campsite. | `AdminController`, `ImageRecord`, `AppRepository` |

### 19. QRCodeService

**Class:** `QRCodeService`

**Purpose:** Generate campsite QR codes and check scanned codes.

| Responsibilities | Collaborators |
| --- | --- |
| Generate a unique QR code linked to the campsite's saved ID. | `Campsite`, `CampsiteController` |
| Check that the scanned code is valid, then load the campsite's current details. | `CampsiteController`, `AppRepository` |
| Report invalid or unrelated codes and unavailable campsites. A scan must not make a removed campsite available again or join a lottery automatically. | `Campsite`, `CampsiteController` |
| Tell the screen if scanning was cancelled or camera permission was denied. Let the screen handle permission requests and navigation. | `CampsiteController` |

### 20. ReservationExporter

**Class:** `ReservationExporter`

**Purpose:** Create a CSV file for an entrant's own reservation or cancellation.

| Responsibilities | Collaborators |
| --- | --- |
| Export only the current entrant's own reservations. | `ReservationController`, `UserProfile`, `Reservation` |
| Create a valid CSV with the reservation ID, campsite, stay dates, and status. Add the cancellation time for cancelled reservations. | `Reservation`, `Campsite` |
| Return the CSV file when export succeeds. If export fails, return an error so the app does not show a successful download. | `ReservationController` |

### 21. AppRepository

**Class:** `AppRepository`

**Purpose:** Save and load application data.

| Responsibilities | Collaborators |
| --- | --- |
| Save and load app records, keeping their IDs unchanged. Provide updates when stored data changes, and report loading or saving errors. | `UserProfile`, `Campsite`, `Lottery`, `LotteryEntry`, `Reservation`, `NotificationRecord`, `ReservationMessage`, `Rating`, `ImageRecord` |
| Load the current entrant's or owner's records. Require admin permission before loading admin lists or logs. | `ProfileController`, `CampsiteController`, `LotteryController`, `ReservationController`, `CommunicationController`, `AdminController` |
| Save the reservation and mark its invitation used together. Prevent duplicate entries and enforce waitlist capacity when requests happen at the same time. Keep one draw result per lottery and prevent double bookings. | `LotteryController`, `LotteryDrawService`, `ReservationController` |
| Check database and backend permissions before reading private records or saving changes. Block private access for deleted profiles and owner actions for revoked owners. | `UserProfile`, `AdminController`, `RemovalService` |
| Keep record IDs and saved content needed for past reservations and logs after related profiles or listings are removed. | `RemovalService`, `ImageService` |
