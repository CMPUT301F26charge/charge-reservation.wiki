Part 4: Object-Oriented Design
The following six views describe the same application. Repeated classes are shared components, not separate implementations. Solid associations represent domain links or held references; dashed arrows represent dependencies. `composable` nodes represent Kotlin functions, and Cloud Function nodes represent JavaScript services rather than Kotlin classes. Method parameters are abbreviated where the complete signature would obscure the design.
1. Domain models
```mermaid
classDiagram
direction TB
class UserProfile {
        +String id
        +String name
        +String email
        +String phoneNumber
        +String? profileImageUrl
        +Boolean notificationEnabled
        +Boolean isEntrant
        +Boolean isOwner
        +Boolean isAdmin
        +Boolean removed
    }
class Campsite {
        +String id
        +String ownerId
        +String name
        +String description
        +List~String~ promoImageUrls
        +List~String~ tags
        +Int? maxOccupancy
        +Double? pricePerNight
        +Double? averageRating
        +Int ratingCount
        +Boolean removed
        +String rules
        +String cancellationPolicy
        +String location
        +Double? latitude
        +Double? longitude
    }
class AvailabilityDay {
        +String campsiteId
        +LocalDate? date
        +Int? guestCapacity
        +Int bookedGuests
    }
class Lottery {
        +String id
        +String ownerId
        +List~String~ campsiteIds
        +Instant? registrationStartAt
        +Instant? registrationEndAt
        +Instant? bookingDeadline
        +LocalDate? bookingStartDate
        +LocalDate? bookingEndDate
        +ZoneId? timeZone
        +Int? waitlistCapacity
        +Int? waitlistSize
        +Int? winnerCount
        +Instant? drawCompletedAt
        +List~String~ contributedCampsiteIds
    }
class LotteryParticipation {
        +String lotteryId
        +String entrantId
        +Instant? joinedAt
        +ParticipationStatus status
        +String? reservationId
        +String? entrantDisplayName
    }
class Reservation {
        +String id
        +String campsiteId
        +String lotteryId
        +String entrantId
        +Instant? createdAt
        +LocalDate? checkInDate
        +LocalDate? checkOutDate
        +Int? guestCount
        +ReservationStatus status
        +Instant? statusChangedAt
        +String? statusChangeReason
        +String? entrantDisplayName
    }
class Rating {
        +String campsiteId
        +String raterId
        +Int? score
        +String? text
        +String? raterName
        +Instant? createdAt
    }
class Message {
        +String id
        +String senderId
        +String recipientId
        +String content
        +Instant? createdAt
    }
class Notification {
        +String id
        +String? senderId
        +String recipientId
        +NotificationType? type
        +String content
        +Instant? createdAt
        +String? lotteryId
        +String? reservationId
        +String? campsiteId
        +NotificationSendStatus sendStatus
        +String? announcementId
    }
class AdminImage {
        +String documentId
        +String name
        +String url
        +AdminImageType type
    }
class ReservationStatus {
    <<enumeration>>
    CONFIRMED
    CANCELLED
    REJECTED
}
class ParticipationStatus {
    <<enumeration>>
    WAITING
    WITHDRAWN
    NOT_SELECTED
    INVITED
    DECLINED
    USED
    EXPIRED
    CANCELLED
}
class NotificationType {
    <<enumeration>>
    SYSTEM
    OWNER_CUSTOM
}
class NotificationSendStatus {
    <<enumeration>>
    PENDING
    SENT
    FAILED
    SKIPPED
}
class AdminImageType {
    <<enumeration>>
    PROFILE
    CAMPSITE
}
UserProfile "1" -- "0..*" Campsite : owns
UserProfile "1" -- "0..*" Lottery : manages
UserProfile "1" -- "0..*" LotteryParticipation : enters
UserProfile "1" -- "0..*" Reservation : books
Campsite "1" -- "0..*" AvailabilityDay : offers
Campsite "1" -- "0..*" Reservation : receives
Lottery "0..*" -- "0..*" Campsite : includes
Lottery "1" -- "0..*" LotteryParticipation : tracks
Lottery "1" -- "0..*" Reservation : authorizes
LotteryParticipation "1" -- "0..1" Reservation : produces
Campsite "1" -- "0..*" Rating : receives
UserProfile "1" -- "0..*" Rating : writes
UserProfile "1" -- "0..*" Message : sends
UserProfile "1" -- "0..*" Message : receives
UserProfile "1" -- "0..*" Notification : receives
UserProfile "0..1" -- "0..*" Notification : sends
Lottery "0..1" -- "0..*" Notification : concerns
Reservation "0..1" -- "0..*" Notification : concerns
Campsite "0..1" -- "0..*" Notification : concerns
Reservation --> ReservationStatus
LotteryParticipation --> ParticipationStatus
Notification --> NotificationType
Notification --> NotificationSendStatus
AdminImage --> AdminImageType
```
Design notes: Roles are flags on UserProfile, not subclasses. Associations represent persisted ID references rather than in-memory ownership. A used lottery invitation can produce at most one reservation. A campsite rating is unique per entrant and campsite. Reservation completion is derived from dates, not a separate status.
2. Entrant design
```mermaid
classDiagram
direction TB
class ExploreCampsitesScreen {
        <<composable>>
    }
class CampsiteDetailsScreen {
        <<composable>>
    }
class CampsiteFilter {
        <<file functions>>
        +filterCampsites()
    }
class CampsiteQrCode {
        <<object>>
        +encode()
        +decode()
    }
class CampsiteRepository {
        +generateCampsiteId()
        +createCampsite()
        +updateCampsite()
        +listenToOwnerCampsites()
        +listenToActiveCampsites()
        +getAvailability()
    }
class LotteryLookupRepository {
        +getLotteryTitle()
        +listenToCampsiteLotteries()
    }
class LotteryParticipationRepository {
        +getMine()
        +listenForEntrant()
        +ownerLotteryEntrants()
        +join()
        +leave()
    }
class EntrantLotteriesScreen {
        <<composable>>
    }
class LotteryActionButton {
    <<composable>>
}
class LotteryActionState {
    +LotteryButtonState buttonState
    +Boolean isWorking
    +String error
    +Instant now
    +Int waitlistCount
}
class LotteryButtonState {
    <<enumeration>>
}
class InvitationBookingScreen {
        <<composable>>
    }
class RulesAcknowledgementScreen {
        <<composable>>
    }
class InvitationBookingViewModel {
    -InvitationBookingRepository repository
    +StateFlow~BookingUiState~ state
        +load()
        +selectCampsite()
        +setGuestCount()
        +onNightTapped()
        +clearSelection()
        +book()
        +messageShown()
    }
class InvitationBookingRepository {
        +loadInvitation()
        +loadNights()
        +bookStay()
    }
class BookingUiState {
    +Boolean loading
    +InvitationDetails? details
    +String? selectedCampsiteId
    +List~NightOption~ nights
    +Int guestCount
    +LocalDate? rangeStart
    +LocalDate? rangeEnd
    +Boolean submitting
    +BookingConfirmation? confirmation
    +isBookable(night) Boolean
}
class BookingConfirmation {
    +String reservationId
    +String campsiteName
    +LocalDate checkIn
    +LocalDate checkOut
    +Int guestCount
}
class InvitationDetails {
    +Lottery lottery
    +String participationDocId
    +LotteryParticipation participation
    +List~Campsite~ campsites
}
class NightOption {
    +String docId
    +LocalDate date
    +Int capacity
    +Int booked
    +Int remaining
}
class BookingsScreen {
        <<composable>>
    }
class ActiveReservationsScreen {
        <<composable>>
    }
class PastReservationsScreen {
        <<composable>>
    }
class ReservationDetailsScreen {
        <<composable>>
    }
class ReservationConfirmationScreen {
        <<composable>>
    }
class ReservationRepository {
        +cancelReservation()
        +rejectReservation()
        +listenToEntrantReservations()
        +listenToConfirmedCampsiteReservations()
        +listenToCampsiteReservations()
        +parseDate()
        +parseInstant()
    }
class ActiveReservationFilter {
        <<object>>
        +filter()
    }
class PastReservationFilter {
        <<object>>
        +filter()
    }
class ReservationCancellation {
        <<object>>
        +canCancel()
        +bookedNights()
        +restoredBookedGuests()
    }
class ReservationCsv {
        <<object>>
        +generate()
        +generateCancellation()
    }
class CreateReviewScreen {
        <<composable>>
    }
class ReviewsScreen {
        <<composable>>
    }
class ReviewRepository {
        +listenToCampsiteReviews()
        +getReviewEligibility()
        +createReview()
    }
class ReviewEligibility {
    <<enumeration>>
}
BookingUiState --> InvitationDetails
BookingUiState --> NightOption
BookingUiState --> BookingConfirmation
InvitationBookingViewModel --> InvitationBookingRepository
InvitationBookingViewModel --> BookingUiState
ReservationRepository ..> ReservationCancellation
InvitationBookingRepository ..> InvitationDetails
InvitationBookingRepository ..> NightOption
ExploreCampsitesScreen ..> CampsiteRepository
ExploreCampsitesScreen ..> CampsiteFilter
ExploreCampsitesScreen ..> CampsiteQrCode
EntrantLotteriesScreen ..> LotteryParticipationRepository
EntrantLotteriesScreen ..> LotteryLookupRepository
InvitationBookingScreen ..> InvitationBookingViewModel
InvitationBookingScreen ..> RulesAcknowledgementScreen
BookingsScreen ..> ReservationRepository
BookingsScreen ..> ActiveReservationsScreen
BookingsScreen ..> PastReservationsScreen
BookingsScreen ..> ReservationDetailsScreen
ActiveReservationsScreen ..> ActiveReservationFilter
PastReservationsScreen ..> PastReservationFilter
ReservationDetailsScreen ..> ReservationCsv
CreateReviewScreen ..> ReviewRepository
ReviewRepository ..> ReviewEligibility
LotteryActionButton ..> LotteryActionState
LotteryActionState --> LotteryButtonState
```
Design notes: Booking uses MVVM: the screen observes BookingUiState and the ViewModel delegates persistence to InvitationBookingRepository. Rules acknowledgement gates booking. Reservation cancellation restores capacity transactionally. Filters classify stays by status and date; review eligibility requires a completed stay.
3. Owner design
```mermaid
classDiagram
direction TB
class OwnerCampsiteListScreen {
        <<composable>>
    }
class OwnerCampsiteDetailsScreen {
        <<composable>>
    }
class CreateCampsiteScreen {
        <<composable>>
    }
class EditCampsiteScreen {
        <<composable>>
    }
class OwnerCampsiteFilter {
        <<object>>
        +filter()
    }
class CampsiteRepository {
        +generateCampsiteId()
        +createCampsite()
        +updateCampsite()
        +listenToOwnerCampsites()
        +listenToActiveCampsites()
        +getAvailability()
    }
class OwnerBookedDatesScreen {
        <<composable>>
    }
class OwnerReservationsScreen {
        <<composable>>
    }
class OwnerReservationFilter {
        <<object>>
        +filter()
    }
class OwnerReservationCategory {
    <<enumeration>>
}
class ReservationRepository {
        +cancelReservation()
        +rejectReservation()
        +listenToEntrantReservations()
        +listenToConfirmedCampsiteReservations()
        +listenToCampsiteReservations()
        +parseDate()
        +parseInstant()
    }
class ReservationCancellation {
        <<object>>
        +canCancel()
        +bookedNights()
        +restoredBookedGuests()
    }
class ReservationDetailsScreen {
        <<composable>>
    }
class OwnerLotteryEntrantsScreen {
        <<composable>>
    }
class OwnerLotteriesScreen {
        <<composable>>
    }
class ShareLotteryInvitationScreen {
        <<composable>>
    }
class JoinSharedLotteryScreen {
        <<composable>>
    }
class CreateLotteryScreen {
        <<composable>>
    }
class LotteryRepository {
        +generateLotteryId()
        +createLottery()
        +updateLottery()
        +getOwnerLottery()
        +getOwnerLotteries()
        +getOwnerCampsiteLotteries()
        +createSharedLotteryInvitation()
        +acceptSharedLotteryInvitation()
    }
class LotteryParticipationRepository {
        +getMine()
        +listenForEntrant()
        +ownerLotteryEntrants()
        +join()
        +leave()
    }
class ReservationMessagingScreen {
        <<composable>>
    }
class CreateNotificationScreen {
        <<composable>>
    }
class OwnerNotificationRepository {
        +sentAnnouncements()
        +getCampsiteLotteries()
        +findRecipients()
        +send()
    }
class SentNotificationsScreen {
        <<composable>>
    }
ReservationRepository ..> ReservationCancellation
OwnerCampsiteListScreen ..> OwnerCampsiteFilter
OwnerBookedDatesScreen ..> ReservationRepository
OwnerReservationsScreen ..> ReservationRepository
OwnerReservationsScreen ..> OwnerReservationFilter
OwnerReservationsScreen ..> ReservationDetailsScreen
OwnerLotteryEntrantsScreen ..> LotteryParticipationRepository
OwnerLotteriesScreen ..> LotteryRepository
ShareLotteryInvitationScreen ..> LotteryRepository
JoinSharedLotteryScreen ..> LotteryRepository
CreateNotificationScreen ..> OwnerNotificationRepository
SentNotificationsScreen ..> OwnerNotificationRepository
OwnerReservationFilter ..> OwnerReservationCategory
```
Design notes: Owners manage listings, nightly capacity, shared lotteries and reservations. OwnerReservationFilter separates active, past and cancelled/rejected stays. Repository operations encapsulate persistence; rejection updates status and restores capacity. Creation/editing screens submit data through navigation callbacks.
4. Administrator design
```mermaid
classDiagram
direction TB
class AdminMenuScreen {
        <<composable>>
    }
class AdminCampsitesRoute {
    <<composable>>
}
class AdminProfilesRoute {
    <<composable>>
}
class AdminNotificationLogsRoute {
    <<composable>>
}
class AdminManagementRepository {
    +loadCampsites()
    +loadProfiles()
    +loadNotificationLogs()
    +campsiteRemovalSummary(id)
    +profileRemovalSummary(id)
    +removeCampsite(id)
    +removeProfile(id)
    +removeOwnerRole(targetId)
}
class AdminCampsiteRecord {
    +Campsite campsite
    +String ownerName
    +String ownerEmail
}
class AdminRemovalSummary {
    +Int confirmedReservations
    +Int lotteryRecords
    +Int ownedCampsites
    +Int ownedLotteries
}
class AdminNotificationLog {
    +String id
    +String? senderId
    +String recipientId
    +String content
    +String type
    +String sendStatus
}
class AdminImagesRoute {
        <<composable>>
    }
class AdminImagesScreen {
        <<composable>>
    }
class AdminImageRepository {
        +loadImages()
        +removeImage()
    }
class OwnerPrivilegeScreen {
        <<composable>>
    }
class OwnerPrivilegeRepository {
        +removeOwnerPrivileges()
    }
class ReviewModerationScreen {
        <<composable>>
    }
class ReservationMessagesScreen {
        <<composable>>
    }
class AdminRemovalFunction {
    <<Cloud Function module>>
    +removeCampsite()
    +removeProfile()
}
class OwnerPrivilegesFunction {
        <<Cloud Function>>
        +removeOwnerPrivileges()
    }
class ReviewModerationFunction {
        <<Cloud Function>>
        +moderateReview()
    }
class Firestore {
        <<external service>>
    }
OwnerPrivilegeRepository ..> OwnerPrivilegesFunction
ReviewModerationScreen ..> ReviewModerationFunction
ReservationMessagesScreen ..> Firestore : reads messages
ReviewModerationScreen ..> Firestore : reads ratings
OwnerPrivilegeScreen ..> Firestore : reads owners
OwnerPrivilegeScreen ..> OwnerPrivilegeRepository
AdminImageRepository ..> Firestore
OwnerPrivilegesFunction ..> Firestore
ReviewModerationFunction ..> Firestore
AdminMenuScreen ..> OwnerPrivilegeScreen
AdminMenuScreen ..> ReviewModerationScreen
AdminMenuScreen ..> AdminImagesRoute
AdminMenuScreen ..> ReservationMessagesScreen
AdminImagesRoute ..> AdminImageRepository
AdminImagesRoute ..> AdminImagesScreen
AdminMenuScreen ..> AdminCampsitesRoute
AdminMenuScreen ..> AdminProfilesRoute
AdminMenuScreen ..> AdminNotificationLogsRoute
AdminCampsitesRoute ..> AdminManagementRepository
AdminProfilesRoute ..> AdminManagementRepository
AdminNotificationLogsRoute ..> AdminManagementRepository
AdminManagementRepository ..> AdminCampsiteRecord
AdminManagementRepository ..> AdminRemovalSummary
AdminManagementRepository ..> AdminNotificationLog
AdminManagementRepository ..> AdminRemovalFunction
AdminManagementRepository ..> Firestore
AdminRemovalFunction ..> Firestore
```
Design notes: Administrative routes browse profiles, campsites, images and logs. Removal operations use repositories or callable backend functions; written review removal preserves stars, whereas rating removal recalculates the aggregate. Role removal preserves the entrant role. These are application design controls, not a claim of audited Firestore security.
5. Notifications and messaging
```mermaid
classDiagram
direction TB
class NotificationsRoute {
        <<composable>>
    }
class NotificationsScreen {
        <<composable>>
    }
class NotificationsViewModel {
    -NotificationRepository repo
    +StateFlow~List~ notifications
        +setUser()
    }
class NotificationRepository {
        +notificationsEnabledFor()
        +notificationsFor()
    }
class LotteryNotificationRoute {
        <<composable>>
    }
class LotteryNotificationViewModel {
    -LotteryNotificationRepository repo
    +StateFlow~LotteryNotificationState~ state
    +StateFlow~Boolean~ declining
        +onScreenResumed()
        +retry()
        +declineInvitation()
    }
class LotteryNotificationRepository {
        +load()
        +declineInvitation()
    }
class LotteryNotificationData {
    +String lotteryId
    +ParticipationStatus status
    +Instant? bookingDeadline
    +Reservation? reservation
    +List~CampsiteOption~ campsites
    +deadlinePassed(now) Boolean
}
class LotteryNotificationState {
    <<sealed interface>>
}
class CampsiteOption {
    +String id
    +String name
}
class LotteryWonNotificationScreen {
        <<composable>>
    }
class LotteryLostNotificationScreen {
        <<composable>>
    }
class LotteryBookingConfirmedScreen {
        <<composable>>
    }
class CreateNotificationScreen {
        <<composable>>
    }
class SentNotificationsScreen {
        <<composable>>
    }
class OwnerNotificationRepository {
        +sentAnnouncements()
        +getCampsiteLotteries()
        +findRecipients()
        +send()
    }
class NotificationAudience {
    <<sealed interface>>
}
class EntrantGroup {
    <<enumeration>>
}
class NotificationRecipient {
    +String userId
    +String? reservationId
    +Boolean notificationsEnabled
}
class SendResult {
    +Int sentCount
    +Int skippedCount
}
class SentAnnouncement {
    +String id
    +String content
    +Int sentCount
    +Int skippedCount
}
class ReservationMessagingScreen {
        <<composable>>
    }
class ReservationMessagesScreen {
        <<composable>>
    }
class ReservationMessagesFunction {
        <<Cloud Function>>
        +sendReservationMessage()
    }
class ReservationRejectionTrigger {
        <<Cloud Function>>
        +sendReservationRejectionNotification()
    }
class LotteryDrawFunction {
        <<Cloud Function>>
        +runAutomaticLotteryDraws()
    }
class Notification {
        +String id
        +String? senderId
        +String recipientId
        +NotificationType? type
        +String content
        +Instant? createdAt
        +String? lotteryId
        +String? reservationId
        +String? campsiteId
        +NotificationSendStatus sendStatus
        +String? announcementId
    }
class Message {
        +String id
        +String senderId
        +String recipientId
        +String content
        +Instant? createdAt
    }
class Firestore {
        <<external service>>
    }
NotificationsViewModel --> NotificationRepository
LotteryNotificationViewModel --> LotteryNotificationRepository
ReservationMessagingScreen ..> ReservationMessagesFunction
ReservationMessagesScreen ..> Firestore : reads messages
ReservationRejectionTrigger ..> Notification
LotteryDrawFunction ..> Notification
ReservationMessagesFunction ..> Message : writes records
NotificationRepository ..> Notification
NotificationRepository ..> Firestore
OwnerNotificationRepository ..> Notification
OwnerNotificationRepository ..> NotificationRecipient
OwnerNotificationRepository ..> SentAnnouncement
OwnerNotificationRepository ..> Firestore
LotteryNotificationRepository ..> LotteryNotificationData
LotteryNotificationRepository ..> Firestore
ReservationMessagesFunction ..> Firestore
LotteryDrawFunction ..> Firestore
ReservationRejectionTrigger ..> Firestore
NotificationsRoute ..> NotificationsViewModel
NotificationsRoute ..> NotificationsScreen
NotificationsScreen ..> Notification
CreateNotificationScreen ..> OwnerNotificationRepository
SentNotificationsScreen ..> OwnerNotificationRepository
LotteryNotificationRoute ..> LotteryNotificationViewModel
LotteryNotificationRoute ..> LotteryWonNotificationScreen
LotteryNotificationRoute ..> LotteryLostNotificationScreen
LotteryNotificationRoute ..> LotteryBookingConfirmedScreen
LotteryWonNotificationScreen ..> LotteryNotificationData
OwnerNotificationRepository ..> NotificationAudience
OwnerNotificationRepository ..> SendResult
NotificationAudience ..> EntrantGroup
LotteryNotificationData --> CampsiteOption
LotteryNotificationViewModel --> LotteryNotificationState
```
Design notes: Observer-style updates use Firestore listeners and StateFlow. Owner announcements resolve recipients and respect notification preferences. Lottery results and reservation rejection generate system notifications. Owner-to-entrant messages are stored separately from notifications; the admin view reads message logs.
6. Application architecture
```mermaid
classDiagram
direction TB
class MainActivity {
    -AuthRepository authRepository
    -UserProfileRepository userProfileRepository
    -AppLaunchState appLaunchState
        +onCreate()
        -launchApp()
    }
class AppLaunchState {
        <<sealed>>
    }
class AppNavigation {
        <<composable>>
    }
class HomeScreen {
        <<composable>>
    }
class AppBottomBar {
    <<composable>>
}
class AuthRepository {
        +getOrCreateUserId()
    }
class UserProfileRepository {
        +removeProfileImage()
        +createProfile()
        +getProfile()
        +deleteProfile()
        +updateNotificationPreference()
        +updateProfile()
        +ensureAdminRoles()
    }
class CreateProfileScreen {
        <<composable>>
    }
class EditProfileScreen {
        <<composable>>
    }
class ProfileMenuScreen {
        <<composable>>
    }
class ProfileSettingsScreen {
        <<composable>>
    }
class PoliciesScreen {
    <<composable>>
}
class CampsiteRepository {
        +generateCampsiteId()
        +createCampsite()
        +updateCampsite()
        +listenToOwnerCampsites()
        +listenToActiveCampsites()
        +getAvailability()
    }
class LotteryRepository {
        +generateLotteryId()
        +createLottery()
        +updateLottery()
        +getOwnerLottery()
        +getOwnerLotteries()
        +getOwnerCampsiteLotteries()
        +createSharedLotteryInvitation()
        +acceptSharedLotteryInvitation()
    }
class LotteryLookupRepository {
        +getLotteryTitle()
        +listenToCampsiteLotteries()
    }
class ReservationRepository {
        +cancelReservation()
        +rejectReservation()
        +listenToEntrantReservations()
        +listenToConfirmedCampsiteReservations()
        +listenToCampsiteReservations()
        +parseDate()
        +parseInstant()
    }
class InvitationBookingRepository {
        +loadInvitation()
        +loadNights()
        +bookStay()
    }
class ReviewRepository {
        +listenToCampsiteReviews()
        +getReviewEligibility()
        +createReview()
    }
class NotificationRepository {
        +notificationsEnabledFor()
        +notificationsFor()
    }
class AdminManagementRepository {
    +loadCampsites()
    +loadProfiles()
    +loadNotificationLogs()
    +campsiteRemovalSummary(id)
    +profileRemovalSummary(id)
    +removeCampsite(id)
    +removeProfile(id)
    +removeOwnerRole(targetId)
}
class OwnerPrivilegeRepository {
        +removeOwnerPrivileges()
    }
class FirebaseAuth {
        <<external service>>
    }
class FirebaseStorage {
    <<external service>>
}
class FirebaseFunctions {
    <<external service>>
}
class Firestore {
        <<external service>>
    }
MainActivity --> AppLaunchState
MainActivity --> AuthRepository
MainActivity --> UserProfileRepository
MainActivity ..> AppNavigation
AuthRepository ..> FirebaseAuth
InvitationBookingRepository ..> FirebaseAuth
UserProfileRepository ..> Firestore
CampsiteRepository ..> Firestore
LotteryRepository ..> Firestore
LotteryLookupRepository ..> Firestore
ReservationRepository ..> Firestore
InvitationBookingRepository ..> Firestore
ReviewRepository ..> Firestore
NotificationRepository ..> Firestore
AppNavigation ..> CampsiteRepository
AppNavigation ..> UserProfileRepository
AppNavigation ..> LotteryLookupRepository
AppNavigation ..> LotteryRepository
AppNavigation ..> ProfileMenuScreen
AdminManagementRepository ..> Firestore
AppNavigation ..> AppBottomBar
AppNavigation ..> PoliciesScreen
UserProfileRepository ..> FirebaseStorage
CampsiteRepository ..> FirebaseStorage
OwnerPrivilegeRepository ..> FirebaseFunctions
AppNavigation ..> EditProfileScreen
AppNavigation ..> ProfileSettingsScreen
MainActivity ..> CreateProfileScreen
AppNavigation ..> HomeScreen
AdminManagementRepository ..> FirebaseFunctions
```
Design notes: Repository pattern separates persistence from presentation. MVVM is used in booking and notification flows; other Compose screens manage local state and callbacks. MainActivity handles launch/authentication state; AppNavigation coordinates role-based routes. Firebase services are external dependencies, not application classes.