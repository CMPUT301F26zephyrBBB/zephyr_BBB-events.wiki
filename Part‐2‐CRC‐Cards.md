

# Project Part 2 - CRC Cards


## Overview

This page contains the Class-Responsibility-Collaborator (CRC) cards for the Campsite Reservation System.

Each card identifies a class, its responsibilities, and the other classes it collaborates with.

---

## 1. Entrant CRC Cards

**Assigned Members:** Michael and Moksh

### Class: [Class Name]

| Responsibilities | Collaborators |
|---|---|
| 1. | 1. |
| 2. | 2. |
| 3. | 3. |

---

## 2. Campsite Owner CRC Cards

**Assigned Members:** Manroj and Faizaan



### Class: CampsiteOwner

**User Stories:** US 02.01.01, US 02.03.01

| Responsibilities | Collaborators |
|---|---|
| Register campsites | Campsite |
| Maintain owned campsites | Campsite |
| Retrieve list of owned campsites | Campsite |

---

### Class: Campsite

**User Stories:** US 02.01.02, US 02.01.03, US 02.01.04

| Responsibilities | Collaborators |
|---|---|
| Store campsite information | CampsiteOwner |
| Update campsite details | CampsiteOwner |
| Provide campsite details | CampsiteOwner |
| Maintain campsite location and amenities | CampsiteOwner |

---

### Class: QRCodeGenerator

**User Story:** US 02.02.01

| Responsibilities | Collaborators |
|---|---|
| Generate unique campsite QR code | Campsite |
| Encode campsite link | Campsite |

---

### Class: Lottery

**User Stories:** US 02.04.01, US 02.04.02, US 02.04.03, US 02.04.04, US 02.04.05, US 02.04.06, US 02.04.07, US 02.05.01

| Responsibilities | Collaborators |
|---|---|
| Maintain campsites included in the lottery | Campsite |
| Maintain lottery registration period | CampsiteOwner |
| Maintain booking period | CampsiteOwner |
| Maintain number of lottery winners | CampsiteOwner |
| Maintain optional waiting-list capacity | WaitingList |
| Update lottery listing information | CampsiteOwner |
| Draw winners after the registration period ends | WaitingList, Reservation |
| Track lottery status | CampsiteOwner |

---

### Class: WaitingList

**User Stories:** US 02.04.07, US 02.09.01

| Responsibilities | Collaborators |
|---|---|
| Maintain entrants interested in a campsite lottery | Entrant, Lottery |
| Add and remove entrants from the waiting list | Entrant |
| Enforce waiting list capacity when specified | Lottery |
| Provide the campsite owner with the list of waiting entrants | CampsiteOwner |

---

### Class: Reservation

**User Stories:** US 02.06.01, US 02.07.01, US 02.07.02, US 02.07.03, US 02.08.01

| Responsibilities | Collaborators |
|---|---|
| Maintain campsite reservation information | Campsite, Entrant |
| Maintain reservation status | CampsiteOwner |
| Track booked campsite dates | Campsite |
| Provide active, past, and cancelled reservations | CampsiteOwner |
| Reject a reservation when required | CampsiteOwner, Entrant |

---

### Class: Notification

**User Stories:** US 02.10.01, US 02.10.02, US 02.11.01

| Responsibilities | Collaborators |
|---|---|
| Create and send notifications to entrants | CampsiteOwner, Entrant |
| Maintain a history of sent notifications | CampsiteOwner |
| Track whether required information has been read or confirmed | Entrant |

---

### Class: Message

**User Story:** US 02.12.01

| Responsibilities | Collaborators |
|---|---|
| Store a message between a campsite owner and an entrant | CampsiteOwner, Entrant |
| Send a message related to a campsite reservation | Reservation |
| Maintain message content and status | CampsiteOwner, Entrant |

---



## 3. Administrator CRC Cards

**Assigned Members:** Seth and Aidan

### Class: [Class Name]

| Responsibilities | Collaborators |
|---|---|
| 1. | 1. |
| 2. | 2. |
| 3. | 3. |

---


