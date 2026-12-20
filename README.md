# Grand Azure Hotel – UI/UX Design

UI/UX design for **Grand Azure Hotel & Resort**, a hotel booking website for a luxury hotel in Kolkata. This repository contains the Figma design file and exported screens created as part of our college project.

> **My role:** UI/UX Designer
> **Project type:** College group project
> **Live website:** [grandazure.onrender.com](https://grandazure.onrender.com/)

---

## Table of Contents

- [About the Project](#about-the-project)
- [Design Files](#design-files)
- [Screens](#screens)
- [Design System](#design-system)
- [Key Components](#key-components)
- [User Flow](#user-flow)
- [Repository Structure](#repository-structure)
- [How to Open the Design](#how-to-open-the-design)
- [Team](#team)

---

## About the Project

Grand Azure is a hotel website where guests can browse rooms, explore facilities, learn about the hotel, create an account, and search for available rooms by date, room type, and number of guests.

The design goal was a clean, premium look that matches a 5-star hotel: a dark navy and gold theme, elegant serif headings, and simple, readable forms.

## Design Files

| File | Description |
|------|-------------|
| `design/grand_azure.fig` | Main Figma file with all screens |
| `screenshots/` | Exported PNGs of each page |

Figma link: _add your Figma share link here_

## Screens

The design contains 5 pages:

| # | Page | What it includes |
|---|------|------------------|
| 1 | **Landing page** | Navigation bar, hero section with booking search form (check-in, check-out, room type, guests), hotel highlights (luxury rooms, happy guests, years of excellence, guest rating), featured rooms, facilities preview, footer |
| 2 | **Login** | Email and password fields, Forgot Password link, Sign In button, link to Register |
| 3 | **Register** | Full name, phone number, password and confirm password (with show/hide), Create Account button, link to Login |
| 4 | **Facilities** | Grid of hotel facilities (pool, spa, restaurant, gym, WiFi, conference hall, parking, room service) |
| 5 | **About & Contact** | Hotel story, stats, contact details (address, phone, email, reception), and a contact form |


## Design System

**Fonts**

- Headings: **Playfair Display** (Bold)
- Body and UI text: **DM Sans** (Regular, Medium, SemiBold)

**Colors**

- Primary background: dark navy (`#1a1a2e`)
- Accent: gold (buttons, highlights)
- Text: white and light neutrals on dark backgrounds

**Style**

- Dark, premium look with gold call-to-action buttons
- Card-based layout for rooms and facilities
- Uppercase small labels for section headings and form fields (for example, "OUR ROOMS", "CHECK-IN DATE")

## Key Components

- **Navigation bar:** logo, Home, Rooms, Facilities, About, Login, Register
- **Booking search form:** check-in/out dates, room type, guests, Search Rooms button
- **Room card:** room name and number, short description, amenities, price per night, max guests, View Details button
- **Facility card:** icon, title, short description
- **Auth forms:** login and register cards with labeled inputs
- **Footer:** about text, quick links, contact info, hours

## User Flow

```
Landing page ──► Rooms ──► Room details
     │
     ├──► Facilities
     ├──► About & Contact
     └──► Login ◄──► Register
```

## Repository Structure

```
grand-azure-design/
├── design/
│   └── grand_azure.fig
├── screenshots/
│   ├── landing.png
│   ├── login.png
│   ├── register.png
│   ├── facilities.png
│   └── about.png
└── README.md
```

## How to Open the Design

1. Download `design/grand_azure.fig` from this repository.
2. Open [Figma](https://www.figma.com/) and log in.
3. Click **Drafts → Import file** and select `grand_azure.fig`.
4. The file opens with all 5 pages ready to view.

## Team

| Name | Role |
|------|------|
| _Your Name_ | UI/UX Designer |
| _Teammate_ | Frontend Developer |
| _Teammate_ | Backend Developer |

**College:** _add college name_
**Course:** _add course and semester_

---

© 2026 Grand Azure Hotel – College Project
