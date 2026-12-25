# KnowURSoil - Client Side Application

## Overview

KnowURSoil is a client-side application for a plant monitoring system. It is designed to run on a Raspberry Pi 4 and interfaces with various sensors to monitor soil conditions. The application provides features for user authentication and records environmental data to a PostgreSQL database.

## Features

- **User Authentication**: Secure sign-in to access the application.
- **Soil Data Recording**: Captures soil condition data and sends it to a database.
- **Environmental Monitoring**: Records temperature and humidity data.

## Hardware Requirements

- Raspberry Pi 4
- Color sensor with S0, S1, S2, S3, OUT pins
- DHT11 temperature and humidity sensor
- Necessary connecting wires

## Software Requirements

- Raspberry Pi OS with a desktop, because the app opens a window
- Python 3.9 to 3.11 with Tkinter
- A Postgres database, shared with the [web app](https://github.com/bhavya-chanana/gsc-soilanalyzer)

## Run it yourself

Set up the [web app](https://github.com/bhavya-chanana/gsc-soilanalyzer) first: it creates the database tables, and it's where you make your account.

1. On the Raspberry Pi, install Tkinter and the GPIO library:

   ```bash
   sudo apt update
   sudo apt install -y python3-tk python3-venv libgpiod2
   ```

2. Get the code and install it:

   ```bash
   git clone https://github.com/bhavya-chanana/gsc-client-side-knowURsoil.git
   cd gsc-client-side-knowURsoil
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

3. Copy the settings file, then open `.env` and put in the same `DATABASE_URL` as the web app:

   ```bash
   cp .env.example .env
   ```

   Git ignores `.env`, so your password stays on the Pi.

4. If you didn't create the tables with the web app, run [`schema.sql`](schema.sql) on your database once:

   ```bash
   psql "your-connection-string" -f schema.sql
   ```

5. Connect the sensors as shown below, then start the app:

   ```bash
   python gsc-client-side-soilReader.py
   ```

6. Sign in with the account you made in the web app and press **Record and Send**. The reading then shows up in the web app under **Get User from Sensor**.

## Sensor Connections

Connect the sensors to the Raspberry Pi GPIO pins as follows:

- **Color Sensor**:
- S0 -> GPIO 20
- S1 -> GPIO 21
- S2 -> GPIO 22
- S3 -> GPIO 23
- OUT -> GPIO 24
- **DHT11 Sensor**: Connect the data pin to GPIO 4 (D4)

## File Structure

- `gsc-client-side-soilReader.py`: Main Python script for reading soil sensor data.
- `.env.example`: Template for your own `.env` file.
- `schema.sql`: Creates the database tables.
- `requirements.txt`: Lists all Python dependencies.

## Contributing

Contributions to this project are welcome. Please follow the standard GitHub workflow:

1. Fork the repository.
2. Create a new branch for your feature.
3. Commit your changes.
4. Push to the branch.
5. Submit a pull request.

## License

[Specify the license, if applicable]

## Acknowledgments

- Google Solution Challenge
- Project contributors and maintainers

## License

[Specify the license, if applicable]

## Acknowledgments

- Raspberry Pi Foundation
- Project contributors and maintainers
