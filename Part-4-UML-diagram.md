Object-Oriented Design
The following three class diagrams describe the main application entities, application logic and backend services. Only key attributes and operations are shown. Associations between persisted entities represent ID references rather than in-memory ownership.
Core Domain Model
```mermaid
classDiagram
direction TB
class UserProfile {
 +String id
 +String name
 +String email
 +Boolean isEntrant
 +Boolean isOwner
 +Boolean isAdmin
 +Boolean notificationEnabled
 +Boolean removed
}
class Campsite {
 +String id
 +String ownerId
 +String name
 +Int maxOccupancy
 +Double pricePerNight
 +Double averageRating
 +String rules
 +Boolean removed
}
class Lottery {
 +String id
 +List~String~ campsiteIds
 +Instant registrationEndAt
 +Instant bookingDeadline
 +ZoneId timeZone
 +Int winnerCount
}
class LotteryParticipation {
 +String entrantId
 +String lotteryId
 +ParticipationStatus status
 +String reservationId
}
class Reservation {
 +String id
 +LocalDate checkInDate
 +LocalDate checkOutDate
 +Int guestCount
 +ReservationStatus status
 +String statusChangeReason
}
class AvailabilityDay {
 +LocalDate date
 +Int guestCapacity
 +Int bookedGuests
}
class Rating {
 +String raterId
 +Int score
 +String text
}
UserProfile "1" -- "0..*" Campsite : owns
UserProfile "1" -- "0..*" LotteryParticipation : enters
Lottery "1" -- "0..*" LotteryParticipation : records
Lottery "0..*" -- "0..*" Campsite : includes
LotteryParticipation "1" -- "0..1" Reservation : produces
Campsite "1" -- "0..*" Reservation : receives
Campsite "1" -- "0..*" AvailabilityDay : tracks
Campsite "1" -- "0..*" Rating : receives
UserProfile "1" -- "0..*" Rating : writes
note for UserProfile "Roles are flags, not subclasses."
note for LotteryParticipation "Associations represent stored IDs, not object ownership."
```
Application Design
```mermaid
classDiagram
direction TB
class MainActivity {
 -AppLaunchState appLaunchState
 +onCreate()
 -launchApp()
}
class AuthRepository {
 +getOrCreateUserId()
}
class UserProfileRepository {
 +getProfile()
 +createProfile()
 +updateProfile()
 +deleteProfile()
}
class CampsiteRepository {
 +createCampsite()
 +updateCampsite()
 +listenToActiveCampsites()
 +getAvailability()
}
class LotteryRepository {
 +createLottery()
 +updateLottery()
 +getOwnerLotteries()
 +acceptSharedLotteryInvitation()
}
class LotteryParticipationRepository {
 +join(lotteryId, entrantId)
 +leave(lotteryId, entrantId)
 +getMine(lotteryId, entrantId)
}
class InvitationBookingViewModel {
 +StateFlow~BookingUiState~ state
 +load()
 +selectCampsite(campsiteId)
 +setGuestCount(count)
 +book(rulesAcknowledged)
}
class BookingUiState {
 +InvitationDetails details
 +Int guestCount
 +List~NightOption~ nights
 +BookingConfirmation confirmation
}
class InvitationBookingRepository {
 +loadInvitation(lotteryId)
 +loadNights(campsiteId, lotteryId)
 +bookStay()
}
class ReservationRepository {
 +listenToEntrantReservations()
 +listenToCampsiteReservations()
 +cancelReservation()
 +rejectReservation()
}
class ReservationCancellation {
 <<object>>
 +canCancel()
 +bookedNights()
 +restoredBookedGuests()
}
class OwnerReservationFilter {
 <<object>>
 +filter()
}
class ReviewRepository {
 +getReviewEligibility()
 +createReview()
 +listenToCampsiteReviews()
}
class FirebaseFirestore {
 <<external>>
}
MainActivity --> AuthRepository
MainActivity --> UserProfileRepository
InvitationBookingViewModel --> InvitationBookingRepository
InvitationBookingViewModel --> BookingUiState : exposes
ReservationRepository ..> ReservationCancellation
CampsiteRepository ..> FirebaseFirestore
LotteryRepository ..> FirebaseFirestore
LotteryParticipationRepository ..> FirebaseFirestore
InvitationBookingRepository ..> FirebaseFirestore
ReservationRepository ..> FirebaseFirestore
ReviewRepository ..> FirebaseFirestore
UserProfileRepository ..> FirebaseFirestore
note for InvitationBookingViewModel "MVVM: ViewModel exposes observable UI state and delegates booking persistence."
note for FirebaseFirestore "Repository pattern: persistence operations are encapsulated in repositories."
note for OwnerReservationFilter "Separates reservation filtering from Compose presentation."
```
Administration and Services
```mermaid
classDiagram
direction TB
class Notification {
 +String recipientId
 +NotificationType type
 +String content
 +Instant createdAt
 +NotificationSendStatus sendStatus
}
class Message {
 +String senderId
 +String recipientId
 +String content
 +Instant createdAt
}
class NotificationsViewModel {
 +StateFlow notifications
 +setUser(uid)
}
class NotificationRepository {
 +notificationsEnabledFor(userId)
 +notificationsFor(recipientId)
}
class OwnerNotificationRepository {
 +findRecipients()
 +send()
 +sentAnnouncements(ownerId)
}
class LotteryNotificationViewModel {
 +StateFlow state
 +onScreenResumed(lotteryId, entrantId)
 +declineInvitation()
}
class LotteryNotificationRepository {
 +load(lotteryId, entrantId)
 +declineInvitation(lotteryId, entrantId)
}
class AdminImageRepository {
 +loadImages()
 +removeImage(image)
}
class OwnerPrivilegeRepository {
 +removeOwnerPrivileges()
}
class CloudFunctions {
 <<external service>>
 +removeOwnerPrivileges()
 +moderateReview()
 +sendReservationMessage()
 +runAutomaticLotteryDraws()
 +sendReservationRejectionNotification()
}
class FirebaseFirestore {
 <<external>>
}
NotificationsViewModel --> NotificationRepository
LotteryNotificationViewModel --> LotteryNotificationRepository
NotificationRepository ..> Notification
OwnerNotificationRepository ..> Notification
OwnerPrivilegeRepository ..> CloudFunctions
CloudFunctions ..> Message : writes messages
CloudFunctions ..> FirebaseFirestore
NotificationRepository ..> FirebaseFirestore
OwnerNotificationRepository ..> FirebaseFirestore
LotteryNotificationRepository ..> FirebaseFirestore
AdminImageRepository ..> FirebaseFirestore
note for NotificationsViewModel "Observer-style updates through StateFlow and Firestore listeners."
note for CloudFunctions "Backend operations handle owner removal, moderation, messaging, lottery draws and rejection notifications. Not a Kotlin class."
```
Design Patterns
Repository: Repository classes encapsulate persistence and Firebase operations, separating data access from application and presentation logic.
MVVM: Booking and notification ViewModels expose UI state and delegate data operations to repositories. This pattern is used in these flows rather than uniformly throughout the app.
Observer-style updates: StateFlow and Firestore snapshot listeners allow the UI to react to changes in application state and persisted data.
Firebase services are external dependencies. User roles are represented by flags on UserProfile rather than separate subclasses.