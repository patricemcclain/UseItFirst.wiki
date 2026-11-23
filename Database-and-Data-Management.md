# Database and Data Management

## Overview

A database is an essential part of UseItFirst because it allows the application to store, organize, retrieve, and update grocery information. Without a database, users would lose their inventory information whenever they closed the application.

## Database Selection

UseItFirst will use Firebase Cloud Firestore as its primary database. Firestore is a cloud-based NoSQL database that allows grocery information to be stored and synchronized across devices. Firebase Authentication will also support individual user accounts and help keep each user's information separate.

## Information Stored

The application will store the following information:

- User ID and account information.
- Grocery item names and categories.
- Item quantities.
- Expiration dates.
- Date items were added.
- Notification preferences.

## Data Organization

Each user will have an individual grocery inventory associated with their account. Grocery records will contain the information needed to display pantry items and identify which groceries should be used first.

For example, if a user adds milk with an expiration date of November 28, the application can compare that date with the current date and prioritize the item in the Use First section.

## Data Security

Protecting user information is important. Firebase Authentication will help manage account access, while Firestore security rules will restrict users from accessing other people's grocery information. The application will also use secure connections when communicating with cloud services.

## SQLite and Local Storage

SQLite is another database option supported by Android. It can store information directly on a device and may be useful for offline access. Although Firestore is the planned primary database, SQLite could be considered for future offline functionality.

## Future Improvements

Future database improvements may include barcode scanning, recipe recommendations based on available ingredients, and household sharing so multiple users can manage the same pantry.