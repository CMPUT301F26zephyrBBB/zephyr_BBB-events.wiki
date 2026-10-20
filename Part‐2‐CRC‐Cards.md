

# Project Part 2 - CRC Cards


## Overview

This page contains the Class-Responsibility-Collaborator (CRC) cards for the Campsite Reservation System.

Each card identifies a class, its responsibilities, and the other classes it collaborates with.

---

## 1. Entrant CRC Cards

**Assigned Members:** Michael and Moksh

### Class: Entrant
**User Stories:** US 01.01.06, US 01.02.01, US 01.02.02, US 01.03.01, US 01.03.02, US 01.04.02, US 01.04.03, US 01.05.01, US 01.06.01, US 01.06.02, US 01.07.01

| Responsibilities | Collaborators |
|---|---|
| Store entrant profile information | Lottery |
| Join and leave campsite lotteries | WaitingList |
| Join and leave waiting lists | Reservation |
| Receive notifications about lottery results | Notification |
| Choose campsite and dates or decline after winning | Campsite |
| Receive reservation confirmation | |
| Keep track of active and past reservations | |
| Cancel a reservation | |

### Class: Homepage
**User Stories:** US 01.03.01, US 01.03.02, US 01.05.01, US 01.11.01

| Responsibilities | Collaborators |
|---|---|
| Display the entrant's active reservations | SearchBar |
| Provide access to search and filter | FilterMenu |
| Navigate to the entrant's lotteries | LotteryList |
| Navigate to the entrant's waiting lists | MyWaitingLists |
| Navigate to the entrant's reservations | ReservationList |
| Display lottery result and reservation confirmation notifications | Notification |
| | Reservation |
| Provide access to app policies and guidelines | |

### Class: SearchBar
**User Stories:** US 01.01.01

| Responsibilities | Collaborators |
|---|---|
| Accept a search query from the entrant | CampsiteList |
| Search campsites by the query | Campsite |
| Send search results to the campsite list | FilterMenu |

### Class: FilterMenu
**User Stories:** US 01.01.02

| Responsibilities | Collaborators |
|---|---|
| Open filter options when the filter button is pressed | CampsiteList |
| Filter campsites by location | Campsite |
| Filter campsites by date | Lottery |
| Filter campsites by number of guests | |

### Class: CampsiteList
**User Stories:** US 01.01.03, US 01.01.04

| Responsibilities | Collaborators |
|---|---|
| Display a scrollable list of campsites matching the search and filters | Campsite |
| Show only campsites with an active lottery or waiting list | Lottery |
| Display a summary of each campsite (name, location, maximum occupancy, rating) | WaitingList |
| Open campsite details when a campsite is selected | CampsiteDetails |

### Class: CampsiteDetails
**User Stories:** US 01.01.05, US 01.01.06, US 01.02.01, US 01.02.02

| Responsibilities | Collaborators |
|---|---|
| Display full details of the selected campsite | Campsite |
| Let the entrant join an active lottery, with confirmation | Lottery |
| Let the entrant join the waiting list when no lottery is active | WaitingList |
| Let the entrant leave the waiting list | Entrant |

### Class: LotteryList
**User Stories:** US 01.04.01, US 01.04.02, US 01.04.03

| Responsibilities | Collaborators |
|---|---|
| Display lotteries the entrant has entered | Lottery |
| Display lotteries the entrant has won | Campsite |
| Show available dates to reserve after winning | Reservation |
| Let the entrant choose a campsite and dates in a multiple campsite lottery | Entrant |
| Let the entrant decline a reservation | |

### Class: MyWaitingLists
**User Stories:** US 01.02.02

| Responsibilities | Collaborators |
|---|---|
| Display all waiting lists the entrant is in | WaitingList |
| Let the entrant leave a waiting list | Entrant |

### Class: ReservationList
**User Stories:** US 01.05.02, US 01.06.01, US 01.06.02, US 01.07.01, US 01.07.02

| Responsibilities | Collaborators |
|---|---|
| Display the entrant's active reservations | Reservation |
| Display the entrant's past reservations | Entrant |
| Show details of a selected reservation | Notification |
| Let the entrant cancel a reservation | |
| Export reservation details as a CSV | |
| Provide cancellation confirmation by notification or downloadable CSV | |


### Class: Profile

**User Stories:** US 01.07.03, US 01.08.01, US 01.10.01

| Responsibilities | Collaborators |
|---|---|
| Store entrant personal information | Entrant |
| Update name, email, and phone number | |
| Delete entrant profile | |
| Manage notification preferences | Notification |

---

### Class: DeviceIdentification

**User Story:** US 01.09.01

| Responsibilities | Collaborators |
|---|---|
| Identify entrants using their device | Entrant |
| Maintain a unique device identifier | |
| Allow access without username and password | |

---

### Class: QRCodeScanner

**User Story:** US 01.12.01

| Responsibilities | Collaborators |
|---|---|
| Scan campsite QR codes | Campsite |
| Retrieve campsite information from scanned QR codes | CampsiteDetails |
| Open the corresponding campsite details | |

---

### Class: Rating

**User Story:** US 01.13.01

| Responsibilities | Collaborators |
|---|---|
| Store campsite ratings submitted by entrants | Campsite |
| Associate ratings with an entrant and campsite | Entrant |
| Provide campsite rating information | |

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

**User Story:** US 03.01.01, US 03.02.01, US 03.03.01, US 03.04.01, US 03.05.01, US 03.06.01, US 03.07.01, US 03.08.01, US 03.11.01, US 03.12.01

| Responsibilities | Collaborators |
|---|---|
| Remove registered campsites | Campsite |
| Remove profiles | User |
| Remove images | Image |
| Browse campsites | Campsite |
| Browse profiles | User |
| Browse uploaded images so they can be removed if necessary | Image |
| Remove campsite owners that violate app policy | CampsiteOwner |
| Review logs of all notifications | Notification |
| Review logs of all messages from campsite owners to entrants | Message |
| Can also act as a campsite owner and/or entrant with the admin profile | User |

---

### Class: Campsite

**User Story:** US 03.01.01, US 03.04.01

| Responsibilities | Collaborators |
|---|---|
| Holds campsite information (name, location, details, image, owner) | Image |
| Can be listed for the admin to browse | Administrator |
| Can be removed by the admin, along with its lotteries and reservations | CampsiteOwner |

---

### Class: Image

**User Story:** US 03.03.01, US 03.06.01

| Responsibilities | Collaborators |
|---|---|
| Holds image information (ID, URL, uploader, what it belongs to) | Administrator |
| Can be listed for the admin to browse | User |
| Can be removed by the admin | Campsite |

---

### Class: User

**User Story:** US 03.02.01, US 03.05.01, US 03.07.01, US 03.11.01

| Responsibilities | Collaborators |
|---|---|
| Holds profile information | Image |
| Can be listed for the admin to browse | Administrator |
| Can be removed by the admin | CampsiteOwner |
| Knows which roles it has (entrant, campsite owner, admin) | |
| Knows which role it is currently acting as and can switch role | |

---

### Class: CampsiteOwner

**User Story:** US 03.07.01

| Responsibilities | Collaborators |
|---|---|
| Holds the campsites that the owner registered | Campsite |
| Can be removed by the admin for violating app policy | Administrator |
| Removing the owner also removes their campsites and images | Image |

---

### Class: Notification

**User Story:** US 03.08.01

| Responsibilities | Collaborators |
|---|---|
| Holds notification information | Administrator |
| Knows who sent it and which campsite it relates to | CampsiteOwner |
| Can be listed, searched and filtered for the admin log | Campsite |

---

### Class: Message

**User Story:** US 03.12.01

| Responsibilities | Collaborators |
|---|---|
| Holds message information | Administrator |
| Knows which reservation and campsite it concerns | CampsiteOwner |
| Grouped into a conversation between an owner and an entrant, which the admin can read but not edit | User |

---