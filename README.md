# St. Paul Pet Clinic Management System

## About

A web system for a veterinary clinic. It keeps the records of pets and their owners, and covers a visit from the appointment to the bill. Administrators, staff and clients each have their own pages.

## Features

- **Appointments:** time slots, bookings and staff schedules
- **Pets and owners:** profiles and client records
- **Medical records:** visits, vaccinations and prescriptions, with archive and restore
- **Billing and pharmacy:** services, medicines, receipts and billing history
- **Exports:** billing history to Excel, vaccination records to PDF

## Built with

C#, ASP.NET Core 8 MVC, Entity Framework Core and MySQL. ClosedXML makes the Excel files and QuestPDF makes the PDFs.

## Run it

1. Open `PetClinicSystem.slnx` in Visual Studio with the .NET 8 SDK.
2. Create a MySQL database and set the connection in `PetClinicSystem/appsettings.json`.
3. Run the project.

The repository does not include a database script, so the tables have to be created from the models first.

## Team

A group project by [Carl Justin Lumanglas](https://github.com/cjustindevs) and [Lean0121](https://github.com/Lean0121).
