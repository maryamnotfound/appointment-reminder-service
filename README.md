# Appointment Reminder Service

A Python command-line tool that stores appointments in a JSON file. This is the storage layer the reminder service will build on.

## Setup

Requires Python 3.8 or newer. No extra packages are needed.

```bash
git clone https://github.com/maryamnotfound/appointment-reminder-service.git
cd appointment-reminder-service
```

## Usage

```bash
python app.py list
python app.py add --name "Ali Raza" --date 2026-12-20 --time 14:30 --email ali@example.com
python app.py remove 3
python app.py --help
```

Dates use `YYYY-MM-DD` and times use 24-hour `HH:MM`.

## Sample data

`appointments.json` contains 8 sample appointments. To generate a fresh set (this overwrites the current data):

```bash
python generate_samples.py --force
```

## Files

| File | Purpose |
|---|---|
| `app.py` | The command-line tool |
| `generate_samples.py` | Creates sample appointments |
| `appointments.json` | Stored appointments |

## Test checklist

- [Done] `list` shows a table of appointments, earliest first
- [Done] `add` with valid details prints a confirmation and the entry appears in `list`
- [Done] `remove <id>` prints a confirmation and the entry disappears from `list`
- [Done] `remove 999` shows an error
- [Done] `add` with the date `2026-02-30` is rejected
- [Done] `add` with the time `25:00` is rejected
- [Done] `add` with the email `abc` is rejected
- [Done] A new appointment never reuses a removed ID

## Demo

Demo video:  https://drive.google.com/file/d/19KbozhNYTJmnWsd2uPwhGFj848SU0MOP/view?usp=sharing

## Design notes

- IDs come from a stored `next_id` counter, so a removed ID is never given to another appointment.
- Data is written to a temporary file and then swapped in, to avoid a half-written JSON file.
- Input is validated before saving, so later reminder code can rely on the date and time format.
