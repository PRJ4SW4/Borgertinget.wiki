# Altinget Calendar Scraper

![image](https://github.com/user-attachments/assets/9bfd0963-8d19-4659-b7cc-9f96068b7b47)

## Overview

This system automatically scrapes calendar events from the public Altinget calendar (`https://www.altinget.dk/kalender`), processes the data, and synchronizes it with our application's database. This ensures our internal calendar reflects relevant upcoming political events.

## Core Functionality

1.  **Scraping:** Fetches the HTML content of the Altinget calendar page.
2.  **Parsing:** Uses `HtmlAgilityPack` with specific XPath selectors to extract event details: Date, Time, Title, Location (if available), and the unique Source URL (`href`) for each event link.
3.  **Data Processing:**
    *   Parses dates and times using Danish time (`da-DK`).
    *   Converts the parsed local date/time (assumed Copenhagen time) to UTC (`DateTimeOffset`) for consistent storage.
    *   Handles potential parsing errors gracefully.
4.  **Database Synchronization (`RunAutomation`):**
    *   **Deletes Past Events:** Removes events from the `CalendarEvents` table whose `StartDateTimeUtc` is before the start of the current day (Copenhagen time).
    *   **Scrapes Current Events:** Fetches the latest events from Altinget.
    *   **Fetches Existing DB Events:** Retrieves future events currently stored in the database.
    *   **Compares & Syncs:**
        *   **Adds:** New events found in the scrape (matched by `SourceUrl`) are added to the database.
        *   **Updates:** Existing events (matched by `SourceUrl`) are checked for changes in `Title`, `StartDateTimeUtc`, or `Location`. If changed, the database record is updated. `LastScrapedUtc` is updated.
        *   **Deletes Missing Future Events:** Events present in the database (for today or future) but *not* found in the latest scrape are removed (assuming they were deleted from Altinget).
    *   Saves all changes to the database via `DataContext`.
5.  **Scheduled Execution:** Runs the full `RunAutomation` process automatically once per day at 4:00 AM Copenhagen time.

## Key Components

*   **`AltingetScraperService` (`Services/AutomationServices`):** Contains the core logic for scraping (`ScrapeEventsAsyncInternal`) and database synchronization (`RunAutomation`). Implements `IAutomationService`.
*   **`ScheduledAltingetScrapeService` (`Services/AutomationServices`):** A `BackgroundService` that triggers `AltingetScraperService.RunAutomation()` daily at 4:00 AM Copenhagen time. Handles timezone calculations and uses `IServiceScopeFactory` to correctly resolve scoped dependencies (`DataContext`, `AltingetScraperService`) for each run.
*   **`CalendarEvent` (`Models/Calendar`):** The EF Core entity representing a calendar event stored in the database. `SourceUrl` is a required, unique field used for matching/syncing.
*   **`CalendarEventDTO` (`DTO/Calendar`):** Data Transfer Object used by the API to return event data.
*   **`CalendarController` (`Controllers`):** Provides API endpoints related to the calendar.
*   **`DataContext` (`Data`):** EF Core database context containing the `CalendarEvents` `DbSet`. Includes configuration for the unique index on `CalendarEvent.SourceUrl`.
*   **`Program.cs`:** Registers `AltingetScraperService` (scoped) and `ScheduledAltingetScrapeService` (hosted background service).

## Workflow: Scheduled Sync

1.  `ScheduledAltingetScrapeService` calculates the time until the next 4:00 AM Copenhagen time.
2.  It waits for that duration.
3.  At 4:00 AM, it creates a dependency injection scope.
4.  It resolves an instance of `AltingetScraperService` within that scope.
5.  It calls `scraperService.RunAutomation()`.
6.  `RunAutomation` performs the delete, scrape, compare, add, update, and delete-missing steps as described in "Core Functionality".
7.  `RunAutomation` saves changes via the `DataContext`.
8.  The scope is disposed.
9.  The `ScheduledAltingetScrapeService` calculates the delay until the *next* day's 4:00 AM and repeats.

## API Endpoints

*   **`GET /api/calendar/events`**: Retrieves all future calendar events stored in the database.
*   **`GET /api/calendar/scrape-altinget-now`**: (For Debugging) Triggers an immediate raw scrape of Altinget and returns the unprocessed `ScrapedEventData` list directly, without database interaction.
*   **`POST /api/calendar/run-altinget-automation`**: Manually triggers the full `RunAutomation` sync process (delete past, scrape, sync, delete missing). Returns status message.

## Configuration & Dependencies

*   **Database:** Requires a configured PostgreSQL connection string (`DefaultConnection` in `appsettings.json` / environment variables).
*   **Services:** `AltingetScraperService` and `ScheduledAltingetScrapeService` must be registered in `Program.cs`.
*   **Packages:** `HtmlAgilityPack` for parsing, `Microsoft.EntityFrameworkCore.Npgsql` for database access.
*   **Timezone:** Relies on the server OS having support for "Europe/Copenhagen" (IANA) or "Central European Standard Time" (Windows) timezones for correct scheduling and UTC conversion. The `FindTimeZone` helper attempts to use the appropriate ID.

---

For specific implementation details (XPath selectors, exact parsing logic, error handling), look to the comments within the code files.


## Literature

The following YouTube video was followed to create the basic Webscraper and gain introductory knowledge about the necessary skills to complete it:

https://www.youtube.com/watch?v=Yqo5Gn6pBPM

W3Schools XPath tutorial was essential to figuring out how to scrape the events properly: 

https://www.w3schools.com/xml/xpath_intro.asp