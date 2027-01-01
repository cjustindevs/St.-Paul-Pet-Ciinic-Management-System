# St. Paul Pet Clinic Management System

## About

A web system for a veterinary clinic. It keeps the records of pets and their owners, and covers a visit from the appointment to the bill. Administrators, staff and clients each have their own dashboard.

It is a group project.

## How it works

```mermaid
flowchart TD
    A[Client registers<br/>and adds a pet] --> B[Appointment is booked<br/>in an open time slot]
    B --> C[Staff see the pet]
    C --> D[Medical record, vaccination<br/>or prescription is saved]
    D --> E[Services and medicines<br/>are billed]
    E --> F[PDF receipt]
```

## Features

### Appointments

- Booking by date, service and open time slot
- Longer services take more than one slot, and overlapping bookings are blocked
- Status: pending, confirmed, urgent, completed or cancelled
- Clients see only the appointments of their own pets, and staff see the ones assigned to them

### Pets and owners

- Pet profile with species, breed, birth date, markings, weight and medical history
- Owner profile with contact details and two emergency contacts
- A client account is linked to its owner record at registration

### Medical records

- Visit records, with archive and restore
- Vaccinations, with the date given and the next due date
- Prescriptions, connected to the list of medicines

### Billing and pharmacy

- Services and medicines in one transaction
- A PDF receipt after each transaction
- Billing history with a date filter and search, and export to Excel
- A list of medicines that staff can add to and edit

### Accounts

- Administrators create, edit and remove accounts
- Users can edit their profile and change their password

## User roles

| Role | Main work |
|---|---|
| **Administrator** | Dashboard, accounts, services and all records |
| **Staff** | Assigned appointments, medical records, billing and pharmacy |
| **Client** | Own pets, appointments and records |

## Built with

| Area | Technology |
|---|---|
| Backend | C#, ASP.NET Core 8 MVC |
| Database | MySQL, Entity Framework Core with Pomelo |
| Excel export | ClosedXML |
| PDF receipts | QuestPDF |
| Interface | Razor views |

## Run it

You need Visual Studio, the .NET 8 SDK and MySQL.

```bash
git clone https://github.com/cjustindevs/St.-Paul-Pet-Ciinic-Management-System.git
```

1. Open `PetClinicSystem.slnx` in Visual Studio.
2. Create a MySQL database.
3. Set your connection in `PetClinicSystem/appsettings.json`.
4. Create the tables from the models. The repository does not include a database script.
5. Run the project.

## Project structure

| Path | Contents |
|---|---|
| `PetClinicSystem/Controllers` | Pages and actions for each part of the clinic |
| `PetClinicSystem/Models` | Accounts, owners, pets, schedules, billing and medical records |
| `PetClinicSystem/Data` | Database context |
| `PetClinicSystem/Services/Pdf` | Layout of the PDF receipt |
| `PetClinicSystem/Views` | Razor pages |

## Current limits

This is a school project. Password storage and access control need a review before it is used with real client records.

## Team

- [Carl Justin Lumanglas](https://github.com/cjustindevs)
- [Lean0121](https://github.com/Lean0121)
