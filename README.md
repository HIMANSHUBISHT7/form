# Uttarakhand Rifles Cricket Survey

A survey form for a cricket group: batting, bowling, fielding, fitness and availability
questions, with extra fields that appear only when they apply. Responses are inserted into a
Supabase table.

**Tech:** HTML, CSS, JavaScript, Supabase.

## Run
Open `index.html` through any static web server.

## Before collecting real responses
The key in `supabase.js` is a *publishable* key, which is meant to be public. It is only safe if
Row Level Security is enabled on the table and lets anonymous users insert but not read.
