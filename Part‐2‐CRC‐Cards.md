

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
| Maintain owned campsites | |
| Retrieve list of owned campsites | |

---

### Class: Campsite

**User Stories:** US 02.01.02, US 02.01.03, US 02.01.04

| Responsibilities | Collaborators |
|---|---|
| Store campsite information | CampsiteOwner |
| Update campsite details | |
| Provide campsite details | |
| Maintain campsite location and amenities | |

---

### Class: QRCodeGenerator

**User Story:** US 02.02.01

| Responsibilities | Collaborators |
|---|---|
| Generate unique campsite QR code | Campsite |
| Encode campsite link | |

---

### Class: Lottery

**User Stories:** US 02.04.01, US 02.04.02, US 02.04.03, US 02.04.04, US 02.04.05, US 02.04.06, US 02.04.07, US 02.05.01

| Responsibilities | Collaborators |
|---|---|
| Maintain campsites included in the lottery | Campsite |
| Maintain lottery registration period | CampsiteOwner |
| Maintain booking period | WaitingList|
| Maintain number of lottery winners | Reservation |
| Maintain optional waiting-list capacity | |
| Update lottery listing information | |
| Draw winners after the registration period ends | |
| Track lottery status | |

---

### Class: WaitingList

**User Stories:** US 02.04.07, US 02.09.01

| Responsibilities | Collaborators |
|---|---|
| Maintain entrants interested in a campsite lottery | Lottery |
| Add and remove entrants from the waiting list | CampsiteOwner |
| Enforce waiting list capacity when specified | |
| Provide the campsite owner with the list of waiting entrants | |

---

### Class: Reservation

**User Stories:** US 02.06.01, US 02.07.01, US 02.07.02, US 02.07.03, US 02.08.01

| Responsibilities | Collaborators |
|---|---|
| Maintain campsite reservation information | Campsite |
| Maintain reservation status | CampsiteOwner |
| Track booked campsite dates | |
| Provide active, past, and cancelled reservations | |
| Reject a reservation when required | |

---

### Class: Notification

**User Stories:** US 02.10.01, US 02.10.02, US 02.11.01

| Responsibilities | Collaborators |
|---|---|
| Create and send notifications to entrants | CampsiteOwner |
| Maintain a history of sent notifications | |
| Track whether required information has been read or confirmed | |

---

### Class: Message

**User Story:** US 02.12.01

| Responsibilities | Collaborators |
|---|---|
| Store a message between a campsite owner and an entrant | CampsiteOwner |
| Send a message related to a campsite reservation | Reservation |
| Maintain message content and status | |

---



## 3. Administrator CRC Cards

**Assigned Members:** Seth and Aidan

### Class: Administrator

**User Story:** US 03.01.01, US 03.02.01, US 03.03.01, US 03.04.01, US 03.05.01

| Responsibilities | Collaborators |
|---|---|
| Browse Campsites, Profiles, and Images | Campsites |
| Remove campsites, profiles, and images | CampsiteOwner |
| Review logs of notifications and messages | Image |
| Can also register campsites and join lotteries | User |

---

### Class: Image

**User Story:** US 03.03.01,

| Responsibilities | Collaborators |
|---|---|
| A class that holds image information | Administrator |
|  |  |

---


