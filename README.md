# AeroBook – Flight Reservation System

**Course:** CS312 – Modern Development Tools  
**Group:** 34  
**Final Integrated Project**

## A. Problem Definition & Requirements

### Project description

AeroBook is a desktop flight reservation simulator written in C# with Windows Forms. Users can search for flights, choose a seat on a graphical seat map, enter passenger details, select a simulated payment method and receive a booking reference. A database window provides booking management, search, filters, reports and boarding-pass export. A TCP server connects several clients for live seat updates, messages and announcements.

### Problem definition

Manual airline booking records make it hard to find reservations, prevent duplicate seat assignments and calculate useful statistics. Long-running operations can freeze the user interface, and different copies of the application need a way to exchange updates. AeroBook brings these functions into one application and uses SQL Server transactions to keep passenger, booking and payment records consistent.

### Project objectives

- Provide a simple Windows Forms interface for the booking process.
- Store bookings in a relational SQL Server database and prevent duplicate seats.
- Support adding, viewing, updating, deleting, searching and filtering booking records.
- Display useful statistics and seat availability using GDI+ graphics.
- Keep the application responsive during background export and network communication.
- Support multi-client TCP communication, live seat updates and safe disconnection.

### Target users and main actors

| Actor | Role |
| --- | --- |
| Passenger / booking user | Searches flights, reserves a seat, views their bookings and cancels their own booking. |
| Booking staff / administrator | Uses the Database window to manage reservations and view statistics. |
| Server operator | Starts and stops the TCP server, monitors clients, sends messages and runs an isolated concurrency test. |

The roles describe the course-project workflows. Login is a local demo, not a production authentication or role-based security system.

### Main functional requirements

- Login and sign-up in demo mode; flight search by departure and destination cities.
- Select an available seat from an 8-row, 6-column seat map.
- Validate passenger and simulated payment fields; save a confirmed booking to SQL Server.
- View and cancel bookings associated with the signed-in demo username.
- Manage database bookings with CRUD operations, filters, search and DataGridView binding.
- View booking counts, paid revenue, average ticket price, busiest flights and occupancy charts.
- Export boarding passes and an index CSV in the background with progress and cancellation.
- Connect and disconnect clients, receive live seat updates, exchange chat messages and announcements.
- Handle database errors, invalid inputs, connection failures and simultaneous seat requests.

## B. Technical Documentation

### Main modules and files

| Module | Main files | Purpose |
| --- | --- | --- |
| Client GUI | `WinFormsApp2/Form1.cs`, `Form1.Features.cs`, page `*.Designer.cs` | Login, search, seat selection, passenger form, payment, summary and dashboard. |
| Database | `WinFormsApp2/AeroDb.cs`, `AeroDbScript.cs`, `DatabaseForm.cs`, `database.sql` | Database setup, ADO.NET, CRUD, validation, transactions, search and reports. |
| Graphics | `WinFormsApp2/Visuals.cs`, `Controls.cs` | GDI+ seat map, custom controls, backgrounds, bar and donut charts. |
| Background export | `WinFormsApp2/Net/BoardingPassExporter.cs`, `DatabaseForm.cs` | Parallel PNG boarding-pass export, progress, cancellation and CSV index. |
| Network client | `WinFormsApp2/Net/AeroClient.cs`, `LiveServerForm.cs`, `Form1.Network.cs` | TCP connection, live updates, chat, heartbeat and reconnection. |
| Network server | `AeroBook.Server/ServerForm.cs`, `Core/AeroServer.cs` | TCP listener, concurrent client sessions, logs, announcements, seat-map responses and broadcast. |
| Stress test | `AeroBook.Server/Core/StressTest.cs` | Simultaneous TCP clients and booking synchronization in a separate test-only seat store. |
| Shared protocol | `Shared/Protocol.cs` | UTF-8 line-based messages, escaping and seat-map encoding. |

The solution includes both Windows Forms applications. Designer files, the resource file, source files and project settings are included. The server shares the database access and protocol source with the client through linked compile items.

### Technologies used

- C#, .NET 8 (`net8.0-windows`), Windows Forms and Visual Studio 2022.
- GDI+ / `System.Drawing`, event-driven programming and reusable custom controls.
- SQL Server Express LocalDB, ADO.NET, `Microsoft.Data.SqlClient` 5.2.2.
- `SqlConnection`, `SqlCommand`, `SqlDataReader`, `SqlDataAdapter`, `DataTable`, `BindingSource`, `SqlTransaction` and parameterized queries.
- `Thread`, `Task`, `Task.Run`, `async` / `await`, `Parallel.ForEach`, `CancellationTokenSource`, `Progress<T>`, `lock`, `Interlocked`, `SemaphoreSlim` and `ConcurrentQueue`.
- `TcpListener`, `TcpClient`, `NetworkStream`, `StreamReader` and `StreamWriter` with UTF-8 encoding.

### Build & run instructions

1. Use Windows 10 or 11 (64-bit) and Visual Studio 2022 with the **.NET desktop development** workload, .NET 8 SDK, and SQL Server Express LocalDB installed. Internet is needed for NuGet restore on the first build.
2. Extract the project or clone the repository. Open `AeroBook.sln`, not just an individual source file.
3. Select **Build > Rebuild Solution**. Both `WinFormsApp2` and `AeroBook.Server` should build. Restore NuGet packages if prompted.
4. Right-click the solution, select **Configure Startup Projects** (or **Properties > Startup Project**), choose **Multiple startup projects**, and set `AeroBook.Server` and `WinFormsApp2` to **Start**. Alternatively, start the two projects separately from Solution Explorer.
5. Press F5. In the AeroBook client, wait for database preparation, then use the local demo account `admin` / `1234`, or sign up for a demo user.
6. To test multiple clients, right-click `WinFormsApp2` > **Debug > Start New Instance**. You can also launch the built `AeroBook.exe` again from `WinFormsApp2/bin/Debug/net8.0-windows/win-x64/` after a Debug build.

### Database setup instructions

Default configuration:

| Setting | Value |
| --- | --- |
| SQL Server instance | `(localdb)\MSSQLLocalDB` |
| Database | `AeroBookDb` |
| Authentication | Windows integrated security |

On the first run, AeroBook automatically creates the database, tables, constraints and sample data. An older AeroBook database is upgraded with a nullable `BookingUser` field. A SQL application lock serializes setup across processes. The seed marker avoids restoring deleted sample bookings after subsequent restarts.

If LocalDB is not installed, open **Visual Studio Installer > Modify > Individual components**, install **SQL Server Express LocalDB**, and restart Visual Studio. In a Windows terminal, `sqllocaldb info MSSQLLocalDB` checks the instance and `sqllocaldb start MSSQLLocalDB` starts it if necessary.

Optional manual setup: open `database.sql` in SQL Server Management Studio, connect to `(localdb)\MSSQLLocalDB` using Windows Authentication and execute the entire script. It includes `GO` batch separators. This is not required when automatic setup works. Back up any existing database before testing an upgrade; do not delete your database just to run the project.

For the easiest demonstration, run both clients and the server on the same Windows PC and Windows account, so they use the same LocalDB. For a multi-PC test, use a common SQL Server instance reachable by every process; set the `AEROBOOK_SQL_SERVER` environment variable to that instance name on each computer, then restart the apps/Visual Studio. The Windows accounts need access to the same `AeroBookDb` and appropriate setup permissions. LocalDB itself is not a remote SQL server.

### Database design and transactions

| Table | Purpose |
| --- | --- |
| `Flights` | Flight number, route, time and ticket price. |
| `Passengers` | Passenger details with a unique passport number. |
| `Bookings` | Reservation reference, flight, seat, passenger, date, price and optional demo username. |
| `Payments` | One simulated payment record per booking; deleting a booking deletes its payment. |
| `AppSetup` | Records one-time sample-data initialization. |

A booking uses one ADO.NET transaction to insert or update the passenger, insert the reservation and insert the payment. If one step fails, it rolls back. The unique `UQ_Bookings_Seat` constraint on `(FlightNo, SeatRow, SeatCol)` prevents duplicate seats across clients. This simulator keeps one seat inventory per flight number; departure date is stored with the booking but does not create a separate inventory. Update and rollback demonstrations are available in the Database window. User-input queries use SQL parameters.

The main booking flow, staff database window, seat map, dashboard and reports now read and write the same database. SQL is the source of truth even without a TCP connection. A successful booking or cancellation sends a refresh request to the server, which reads the committed seat state and broadcasts it to the connected clients. The client also reloads the selected flight periodically so database changes are visible when offline. The stress-test seat store is deliberately separate from real booking data.

### Server startup instructions

1. Open `AeroBook.Server` and select port `5050` (or another unused port).
2. Press **Start**. The status shows the listening port and the local/LAN addresses.
3. The server lists active clients, records activity and can send chat messages or announcements.
4. Press **Stop** to disconnect clients and stop listening. Use **Start** again to restart.

### Client connection instructions

1. In the client, log in and open **Live server** from the Home navigation.
2. Enter `127.0.0.1` and `5050` for a same-computer test, then click **Connect**.
3. Open a second client, use a different demo username and connect using the same settings.
4. Test chat, announcements, the online list and seat updates. Click **Disconnect** to close the connection.

| Network configuration | Value |
| --- | --- |
| Default address | `127.0.0.1` (localhost) |
| Default TCP port | `5050` |
| LAN test | Server's actual LAN IPv4 address and matching TCP port |
| Heartbeat | 5 seconds; connection timeout 15 seconds |

Allow the TCP server on a trusted private network in Windows Firewall if prompted. Do not expose the classroom demo directly to the public internet. For multi-PC booking synchronization, use the shared SQL Server configuration above in addition to the TCP connection.

### Multithreading & asynchronous programming features

- The main database preparation, passenger booking, cancellation, dashboard loading and seat refresh use background tasks with `async` / `await`.
- The client has a dedicated background receive thread. The TCP server uses an asynchronous accept loop and a separate task per client.
- `SynchronizationContext.Post` and `InvokeRequired` / `BeginInvoke` marshal network updates back to the Windows Forms UI thread.
- Boarding-pass export uses `Task.Run` and `Parallel.ForEach`, with `Progress<T>`, a progress bar and `CancellationTokenSource`. The CSV lists the passes completed in that run. Output is stored under `Documents/AeroBook/BoardingPasses/`.
- The server stress test connects several bots over TCP, supports cancellation and reports actual attempts. A `lock` protects the test seat state; connected-client lists are also synchronized. `SemaphoreSlim` and queued writes prevent interleaved network messages.
- Try/catch/finally paths handle failure and restore operation controls. SQL constraints and transactions protect real booking records when multiple applications act concurrently.

### Network application features

The protocol uses UTF-8 messages terminated by a newline. `HELLO` / `WELCOME` establish the session; `WATCH` requests a flight's seat map and `SEATS` returns it. `REFRESH` requests a broadcast of the committed seat state and receives a matching `RESULT`. `CHAT`, `NOTICE`, `ONLINE`, `PING`, `PONG`, `BYE` and `KICK` support messages, client lists, heartbeat and disconnection. `BOOK` / `CANCEL` are used only in the isolated `TEST:` seat store for the TCP stress demonstration. Live booking records are stored in SQL rather than sent as personal or payment details over the TCP channel.

Multiple clients can stay connected and exchange messages continuously. A closed connection is detected; the client can reconnect manually or automatically after an unexpected loss. The server serializes session-list changes and outgoing messages.

## Testing and demonstration

Follow [the final test checklist](docs/TEST_CHECKLIST.md) on Windows before submission. Recommended order: build, database initialization, normal booking, second client and competing seat attempt, database CRUD and rollback, reports/export, chat/announcement, isolated stress test, disconnect and reconnect.

### Scope and limitations

This is an academic simulator. Payments are simulated (use fake data only), flights are sample records, login/sign-up is local and in-memory, the Database screen is a staff workflow without production access control, and the TCP connection is unencrypted. Booking history is saved by demo username, not a secure identity. The UI books one passenger/seat per transaction; return dates do not create a second booking. The original contact, rental car and hotel placeholders are not part of the flight reservation functionality. No live airline or payment gateway is connected. Do not enter real passenger or payment information or publish exported boarding passes.

Source-level review and packaging checks were completed for the final archive. A fresh Windows Visual Studio build and SQL Server/TCP runtime tests are still required; the checklist does not claim they have passed.
