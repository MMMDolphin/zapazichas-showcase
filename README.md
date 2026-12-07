# ZapaziChas (online appointment booking for salons, clinics and service centres)

Система за онлайн записване на час за салони, клиники и сервизи.

ZapaziChas is a booking system for businesses that work by appointment: hair and beauty salons, clinics, service centres and studios. Customers book from one link with no registration, the system works out the free times by employee and service, and SMS reminders cut no-shows. Each business has its own profile, employees, services and working hours, kept separate from the others.

**Live:** https://zapazichas.com · **Case study:** https://saitami.bg/en/zapazichas-online-reservations

![ZapaziChas weekly calendar by employee](screenshots/calendar-week.webp)

## What it does for the client

- **Booking without phone calls.** A customer opens the business's link, picks a service, employee, day and free time, enters a name and phone number, and is booked. The link goes on Instagram, Viber or the business website as a button added with one line of code.
- **Free times that are always right.** Times are calculated from each employee's working hours, the service duration and the break between appointments. The owner sets how far ahead and how close to the appointment a customer can book.
- **Fewer empty chairs.** SMS reminders go out 24 hours and 2 hours before the appointment, with a link the customer can use to cancel and free the slot.
- **The day at a glance.** The dashboard shows today's appointments, new customers and revenue; the calendar shows the week by employee; every customer has a visit history.
- **More than appointments.** Products, inventory, suppliers, orders and team tasks live in the same system, with an assistant that finds a free time, books a customer or says which products are running low.
- **On the phone too.** Owners and employees see the day, the calendar and customers in a mobile app. The subscription is paid by card through Stripe after a 14-day trial.

## Key features

- Booking page with no registration
- Available times by employee, service and working hours
- SMS reminders 24 and 2 hours before the appointment
- Cancellation through a link in the SMS
- Weekly calendar with an employee filter
- History for every customer
- A booking button for the business website, added with one line of code
- Inventory, suppliers, orders and tasks
- An assistant that books appointments when asked
- Card subscription with a 14-day trial

## Architecture

```mermaid
flowchart LR
  customer["Customer booking page"] --> web["Next.js web app"]
  owner["Owner dashboard"] --> web
  mobile["Staff mobile app"] --> api[".NET API"]
  web --> api
  api --> db[("PostgreSQL")]
  api --> sms["BulkGate SMS reminders"]
  api --> stripe["Stripe subscriptions"]
  api --> gcal["Google Calendar"]
```

## Stack

- **Web:** Next.js
- **API:** .NET
- **Mobile:** React Native, Expo
- **Data:** PostgreSQL
- **Integrations:** Stripe, BulkGate SMS, Google Calendar

## Screenshots

![Owner dashboard](screenshots/dashboard.webp)
The owner's day: today's appointments, new customers and revenue.

![Staff with services and working days](screenshots/staff.webp)
Employees, their services and working days.

![Online booking settings](screenshots/booking-settings.webp)
Online booking settings: earliest and latest booking time, time step and the break between appointments.

![Statistics](screenshots/statistics.webp)
Revenue by day, the most requested services and the employees with the most appointments.

<img src="screenshots/mobile-app-calendar.webp" alt="Mobile app calendar" width="300">

The salon app: the calendar by day.

All screenshots show demo data, not real customers.

## About

Built and run by [Saitami.bg](https://saitami.bg), custom software from Sofia, Bulgaria. The source code is the client's property and lives in a private repository; this page shows the product.

More of our work: [saitami.bg/en/portfolio](https://saitami.bg/en/portfolio)
