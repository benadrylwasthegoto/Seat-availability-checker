# Seat-availability-checker
# Seatwise — Room 301 Class Register

Seatwise is a student-project demo for finding seats and recording class check-ins. It has a scroll-based Room 301 home page, a seat finder, and sections for the dashboard, timetable, problem statement and charts.

**Live demo:** [seatwise-chcnthpy.manus.space](https://seatwise-chcnthpy.manus.space)

Seatwise was made for Introduction to Problem Solving (IPS). It is not an official college website.

## Features

- Check in with the last three digits of a sample student ID (`001`–`062`); duplicate check-ins return the existing assignment.
- Assign Room 301's 56 seats, prioritizing seats with both a chair and a table.
- Offer sample overflow seats in Rooms 317 and 303 when Room 301 is full.
- Demonstrate teacher login, headcount, room availability, sign-in history and reset controls.
- View a sample timetable, seat map, problem statement and charts.
- Run a small standalone command-line version with `seatwise_demo.py`.

## Project files

```text
app.py                 Python HTTP server and JSON API
seatwise_demo.py       Standalone command-line seating demo
Dockerfile             Python 3.12 container setup
public/index.html      Website structure and page content
public/styles.css      Layout and visual styles
public/app.js          Browser interactions and API requests
public/manus-routes.json Route manifest for the website
```

## Run locally

Use Python 3.12 or later. The server uses only the Python standard library.

From the project root, start the website with:

```bash
python3 app.py
```

On Windows, you can use:

```powershell
py app.py
```

Open [http://localhost:3000](http://localhost:3000) in a browser. The server listens on port `3000` by default. Set the `PORT` environment variable to use another port.

Check that the server is responding at [http://localhost:3000/_app/health](http://localhost:3000/_app/health).

## Run the standalone Python demo

Start interactive check-ins with:

```bash
python3 seatwise_demo.py
```

On Windows, use `py seatwise_demo.py`. Enter an ID from `001` to `062`, or enter `q` to quit.

To automatically simulate all 62 students, run:

```bash
python3 seatwise_demo.py --demo
```

## Run with Docker

Build and start the website container from the project root:

```bash
docker build -t seatwise .
docker run --rm -p 3000:3000 seatwise
```

Then open [http://localhost:3000](http://localhost:3000).

## API overview

The Python server provides these JSON endpoints:

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/_app/health` | Health check |
| `GET` | `/api/state` | Read the current sample register and room state |
| `GET` | `/api/admin/me` | Check the current teacher demo session |
| `POST` | `/api/admin/start` | Start teacher demo login with a sample username |
| `POST` | `/api/admin/confirm` | Confirm the simulated teacher scan |
| `POST` | `/api/admin/logout` | End the teacher demo session |
| `POST` | `/api/signins` | Check in one student ID |
| `POST` | `/api/signins/demo-batch` | Add up to 10 next sample students |
| `POST` | `/api/admin/headcount` | Set the sample headcount; teacher demo session required |
| `POST` | `/api/admin/reset` | Reset the sample register; teacher demo session required |
| `POST` | `/api/admin/rooms/{room_id}/use-up` | Mark a sample room's seats occupied; teacher demo session required |

Example health request:

```bash
curl http://localhost:3000/_app/health
```

## Demo limitations

Register data is stored in the Python process's memory. Restarting or replacing the server clears it, and multiple server instances do not share state. The project has no database or durable attendance storage.

Teacher sign-in and QR confirmation are simulations. They do not verify real identities. Names, schedules, room availability, attendance and chart values are sample data. Do not use this demo to store real attendance records.
