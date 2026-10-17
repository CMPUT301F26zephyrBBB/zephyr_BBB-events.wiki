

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

**Assigned Members:** Manroj and Faizan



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


