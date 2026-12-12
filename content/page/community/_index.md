---
weight: 3
bookFlatSection: true
title: "Join the Community"
date: "2025-06-17"
lastmod: "2025-06-17"
---

# Mwmbl is a Community First

The community is the most important part of Mwmbl, since everything we
do depends on you. We aim to be one of the most friendly, diverse and
welcoming communities on the internet.

# Socials

The main place we hang out is on [our Matrix Space](https://matrix.to/#/#mwmbl:matrix.org)
but we also have a [Discord server](https://discord.gg/SJF689E3Rv),
and a [YouTube channel](https://www.youtube.com/@mwmbl), along with a
bunch of unmaintained socials...

If you like Mwmbl, please get in touch and tell us! Knowing that
people care about Mwmbl is the biggest motivation to keep going :)

# How to help

There are many ways to help:
 - Crawling the web
 - [Curating content](https://book.mwmbl.org/page/curating/)
 - Contributing code
 - Writing documentation
 - [Writing blog posts](https://book.mwmbl.org/page/blog-posts/)
 - Supporting the community
 - Helping form official organisations

If you'd like to help in any way, just get in touch and let us know.

# Running the Mwmbl Crawler with Docker Compose

You can easily run the Mwmbl crawler on your own server using Docker Compose. The crawler is a single Rust program: it picks pages to fetch, obeys each site's `robots.txt`, parses what it fetches, and uploads the results to the Mwmbl API in batches. It needs no database or other service beside it.


## API Key

In order to run the crawler you need an API key. You can create one
yourself:

1. Go to [mwmbl.org](https://mwmbl.org) and log in (or register a
   new account).
2. Click **Account** in the navigation.
3. Under **API Keys**, click **Create API key**.
4. Copy the key immediately — it is only shown once and cannot be
   retrieved later.

Note that each page you crawl is recorded against your account. This
helps us identify and address any fraudulent or harmful crawling
activity.

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/)
- A Mwmbl API key (create one via [Account → Create API key](https://mwmbl.org/account/))

---

## Quick Start

1. **Clone the repository** (if you haven't already):

   ```bash
   git clone https://github.com/mwmbl/mwmbl.git
   cd mwmbl
   ```

2. **Set your API key**

   You can either export your API key in your shell:

   ```bash
   export MWMBL_API_KEY=your-api-key-here
   ```

   Or create a `.env` file in the root of the repository:

   ```env
   MWMBL_API_KEY=your-api-key-here
   ```

3. **Start the crawler**

   ```bash
   docker-compose up -d
   ```

   This will:
   - Build the crawler using `Dockerfile.crawler`
   - Start the crawler
   - Persist crawler data in a volume (`/home/mwmbl/.mwmbl` inside the container)

---

## Configuration Options

You configure the crawler with environment variables, set in the `environment:` block of `docker-compose.yml` or, more simply, in a `.env` file beside it, which Compose substitutes into that block. Each variable is also a command-line flag; `mwmbl-crawl --help` inside the container lists them. A variable you leave out takes the default shown below.

### Required

The crawler refuses to start without these.

| Variable | What it does |
|----------|--------------|
| `MWMBL_API_KEY` | Your API key. Sent with every batch of results you upload, so Mwmbl can record the pages against your account. |
| `MWMBL_CONTACT_INFO` | An email address or URL for the administrators of the sites you crawl. It goes into the `User-Agent` of **every page fetch** (`mwmbl-crawler/<version> (https://github.com/mwmbl/mwmbl/ contact <this>)`), so anyone reading a site's logs can reach you if the crawler causes trouble. Use something you're happy to have public. |

That's all you need to start. The rest are optional.

### Where it talks to and who it is

| Variable | Default | What it does |
|----------|---------|--------------|
| `MWMBL_REMOTE_SERVER` | `https://api.mwmbl.org` | The Mwmbl API the crawler uploads results to (`/api/v1/crawler/results`) and reads its list of curated domains from. Only change it to point at your own development server. |
| `MWMBL_DEVICE_NAME` | *(unset)* | The name your crawler is listed under when you have several. Unset or empty, the crawler makes up `crawler-<number>` the first time it runs and keeps it in its data volume. It never uses your machine's hostname, which often contains your name. |

### Speed and resources

These decide how much work the crawler does at once. The defaults suit a small machine; the next section says how to find better values for yours.

| Variable | Default | What it does |
|----------|---------|--------------|
| `CRAWL_MAX_TASKS` | `16` | The most pages being crawled at the same moment. A page holds one of these slots from the moment the crawler picks its URL until it has been fetched and parsed, so this is the main control on how many pages per second you crawl, and on memory and open connections. Raising it helps while the crawler has idle CPU and network; past that it only adds memory use. |
| `CRAWL_THREADS` | `8` | The threads of the crawler's async runtime, which do all the network work (connections, TLS, downloads) and the bookkeeping around the URL queue. It is **not** one thread per page: `CRAWL_MAX_TASKS` pages share these threads. Around your number of CPU cores is sensible. |
| `BLOCKING_THREADS` | `4` | The most threads used for the CPU-heavy part: parsing the downloaded HTML into a title, an extract and links. They are separate from `CRAWL_THREADS` so a slow parse can't stall network work. |
| `CRAWL_DELAY_SECONDS` | `0.05` | The minimum time between the crawler **starting** one fetch and starting the next, across all sites. It caps how fast new fetches begin at one per delay (20 a second by default) however large `CRAWL_MAX_TASKS` is. `0` removes the cap. It is not a politeness setting: see below for what is. |
| `SUBMIT_MAX_TASKS` | `4` | How many batches of results can be uploading at once. Crawled pages wait in a queue and go up 50 at a time. If uploads can't keep up, the queue holds the newest 2,000 pages and drops the oldest. |

### Politeness is not configurable

Nothing above lets you crawl a site harder than it asks. Whatever you set, the crawler:

- reads `robots.txt` before the first page of a site, and skips anything it disallows;
- fetches from only one URL on a domain at a time, and then leaves the domain alone for the `Crawl-delay` its `robots.txt` asks for, or 5 seconds if it doesn't say;
- backs a domain off for a minute after it answers with an error, doubling each time it happens again, up to six hours;
- only fetches public internet addresses, never your local network.

That is why a high `CRAWL_MAX_TASKS` doesn't hit any one site harder: the extra slots go to *other* sites.

### Set by the Docker image

| Variable | What it does |
|----------|--------------|
| `HOME` | Where the data directory `.mwmbl` is. The image sets it to `/home/mwmbl`; leave it alone. |

---

## Tuning Speed

The best `CRAWL_MAX_TASKS`, `CRAWL_THREADS` and `BLOCKING_THREADS` depend on your CPU, RAM and connection. Mwmbl ships a script that finds them for you by trying values on your own crawler.

### Running the benchmark

Run it in the directory you start your crawler from (the one with `docker-compose.yml`), with your `MWMBL_API_KEY` and `MWMBL_CONTACT_INFO` set in `.env` or your environment. Compose names its project after that directory, so running it from anywhere else won't find your running crawler.

```bash
curl -fsSLO https://raw.githubusercontent.com/mwmbl/mwmbl/main/mwmbl/crawler/benchmark.py
python3 benchmark.py
```

From a checkout of the repository, `make optimize` does the same. It needs only Docker and `python3` 3.9 or later, which Linux and macOS already have; nothing is installed or built. Read the script before you run it if you like: it is one file. If your user can't use `docker` without `sudo`, run it with `sudo python3 benchmark.py`.

It takes **up to about 100 minutes**, so run it when you don't mind your crawler being down for part of the time. Whether it finishes, fails or you interrupt it with Ctrl+C, your crawler is put back running with all the settings it had before.

### What it does

It tunes one setting at a time, in this order, starting from the crawler's defaults:

1. `CRAWL_MAX_TASKS`: 8, 16, 32, 64, 128, 256
2. `CRAWL_THREADS`: 2, 4, 8, 16
3. `BLOCKING_THREADS`: 1, 2, 4, 8

While it sweeps one setting, the others are held at the best values found so far. This takes about a dozen runs where trying every combination would take hundreds. For each value it stops your crawler, starts it with the settings, waits out a 2 minute warmup, then counts for 5 minutes. The score is **pages per minute**: the pages the crawler kept, counted from the `crawled` lines in its logs. Nothing is read from the Mwmbl server.

If two values score within 5% of each other, the smaller one wins, since it uses less memory and CPU for the same work. At the end it prints every run ranked and a `RECOMMENDED` block:

```
RECOMMENDED
CRAWL_MAX_TASKS=64
CRAWL_THREADS=4
BLOCKING_THREADS=2
```

Put those in your `.env` (or the `environment:` block of `docker-compose.yml`) and run `docker compose up -d`.

It leaves `CRAWL_DELAY_SECONDS` and `SUBMIT_MAX_TASKS` as your crawler has them. This matters for the first sweep: the delay caps how fast fetches can *start*, and at the default of `0.05` that is 20 a second, so big values of `CRAWL_MAX_TASKS` can't help. If the biggest value of `CRAWL_MAX_TASKS` wins, lower or zero `CRAWL_DELAY_SECONDS` in your `.env` and run it again. The politeness limits (`robots.txt`, one request at a time per site) apply throughout and are not affected.

### Choosing your own values

Each setting has a flag listing the values to try, and `--warmup` and `--duration` change the timings:

```bash
python3 benchmark.py --tasks 32,64,128 --threads 4,8 --blocking-threads 2,4 --duration 3m
# or, from a checkout:
make optimize ARGS='--tasks 32,64,128 --duration 3m'
```

`python3 benchmark.py --help` lists them all. Use `--compose-file` if your `docker-compose.yml` is somewhere else.

### Reading the results

- One short run per value is noisy, so differences under about 10% mean little.
- If the largest value you tried won, try larger ones.
- It counts pages kept, not whether they were new, so treat the winner as the most your machine can usefully do. Stay within what your connection and the sites you crawl can bear.
- A value that fails (the crawler exits, or keeps no pages) is listed as `FAILED` and never chosen. Check `docker compose logs mwmbl-crawler`.

### Watching by hand

You can also read the crawler's output yourself:

```bash
docker compose logs -f mwmbl-crawler
```

Each page it keeps prints a line like `speed: 37/s | queue 23 | crawled https://example.com/page`. `speed` is the average pages per second since the crawler started, and `queue` is how many crawled pages are waiting to be uploaded; it fills to 50, then a batch goes. If `queue` climbs well past 50, uploads can't keep up (raise `SUBMIT_MAX_TASKS`, or check your connection). If `docker stats` shows spare CPU and `speed` is low, raise `CRAWL_MAX_TASKS`.

---

## Data Persistence

The crawler keeps its data in a named Docker volume mapped to `/home/mwmbl/.mwmbl` inside the container. It holds:

- `crawl-bloom-v2`: a [Bloom filter](https://en.wikipedia.org/wiki/Bloom_filter) of the URLs the crawler has seen, and which domains link to which. It is how the crawler avoids fetching the same page again and finds new domains. It is held in memory and saved every 5 minutes, and it is hundreds of megabytes (a few days in, one crawler's was 470MB), so budget RAM for it. When it gets too full to be accurate it is wiped and starts again.
- `device-name`: the name your crawler reports (see `MWMBL_DEVICE_NAME`).
- `indexing.health`: touched whenever a batch of results is uploaded. The container's health check reports it unhealthy if that has not happened for 10 minutes.

The volume **retains your data between restarts and upgrades**. Without it the crawler would forget every URL it has seen and start from scratch.

---

## Managing the Crawler

Stop the services without removing data:

```bash
docker-compose down
```

Stop and **remove all data** (the crawler's volume):

```bash
docker-compose down -v
```

View logs:

```bash
docker-compose logs -f
```

Access the crawler container:

```bash
docker exec -it mwmbl-crawler bash
```

---

## Automatic Updates (Recommended)

The crawler image follows the `mwmbl/crawler:stable` tag, which is republished on every
crawler release. To keep your crawler up to date without running anything by hand, install
the systemd timer shipped in [`deploy/crawler/`](https://github.com/mwmbl/mwmbl/tree/main/deploy/crawler)
of the repository:

```bash
sudo cp deploy/crawler/mwmbl-crawler-updater.service deploy/crawler/mwmbl-crawler-updater.timer /etc/systemd/system/
echo 'MWMBL_REPO_DIR=/home/crawler/mwmbl' | sudo tee /etc/default/mwmbl-crawler-updater
sudo systemctl daemon-reload
sudo systemctl enable --now mwmbl-crawler-updater.timer
```

(`MWMBL_REPO_DIR` is the clone of the repository on your machine.) The timer runs
`docker compose pull && docker compose up -d` once an hour at a random point within the hour,
so the fleet of volunteer crawlers does not all restart at once.

The server can also refuse an outdated crawler: if your crawler's version is below the
minimum the server accepts, submitting results returns **426 Upgrade Required** and the
crawler waits for the next update instead of submitting. If you see that in
`docker compose logs -f`, an update is on its way — or run the two commands above yourself.

To update manually instead:

```bash
docker compose pull && docker compose up -d
```

---

## Running on Hetzner Cloud (ARM)

For a cost-effective 24/7 crawler setup, we recommend using Hetzner Cloud ARM instances. This guide walks you through setting up a dedicated crawler server.

### 1. Choosing a Server

The best value-for-money option is the **Hetzner CAX11** instance:

- **Specs**: 2 vCPU (ARM64), 4GB RAM, 40GB NVMe
- **Location**: Falkenstein (DE) or Nuremberg (DE) recommended (close to Mwmbl core infrastructure)
- **OS**: Ubuntu 24.04 LTS
- **Networking**: Ensure IPv6 is enabled

### 2. Initial Server Hardening

After creating the instance, SSH into it as root to create a dedicated user and secure the machine.

**Create the 'crawler' user:**

```bash
# Create the user
adduser crawler
usermod -aG sudo crawler
usermod -aG docker crawler

# Setup SSH access for the new user
mkdir -p /home/crawler/.ssh
cp /root/.ssh/authorized_keys /home/crawler/.ssh/
chown -R crawler:crawler /home/crawler/.ssh
chmod 700 /home/crawler/.ssh
chmod 600 /home/crawler/.ssh/authorized_keys
```

**Basic Firewall (UFW):**

```bash
ufw allow ssh
ufw enable
```

### 3. Install Docker

Log in as the crawler user and run the official Docker installation script:

```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```

### 4. Deploying the Mwmbl Crawler

**Clone the repository:**

```bash
git clone https://github.com/mwmbl/mwmbl.git
cd mwmbl
```

**Create the configuration:**

Create a `.env` file in the mwmbl directory:

```env
MWMBL_API_KEY=your_api_key_here
MWMBL_CONTACT_INFO=yourname@example.com (Mwmbl Crawler Operator)
```

> **Note**: To get an API key, log in at [mwmbl.org](https://mwmbl.org) and go to **Account → Create API key**. The key is shown only once, so copy it straight away.

**Performance settings:**

The defaults are modest enough for the CAX11. To tune them for your machine, see [Tuning Speed](#tuning-speed).

**Launch the Crawler:**

```bash
docker compose up -d --build
```

### 5. Maintenance Commands

| Action | Command |
|--------|---------|
| Check Logs | `docker compose logs -f mwmbl-crawler` |
| Monitor Resources | `docker stats` |
| Update Crawler | `docker compose pull && docker compose up -d` |
| Restart | `docker compose restart` |

### 6. Local Shortcuts (Optional)

To make managing the crawler easier, add this to your local `~/.ssh/config` file:

```
Host mwmbl
    HostName [YOUR_SERVER_IP]
    User crawler
    IdentityFile ~/.ssh/your_key
```

You can then log in by simply typing `ssh mwmbl`.

---

## Need Help?

If you run into any issues or have questions, feel free to [open an issue](https://github.com/mwmbl/mwmbl/issues) or get in touch with the team.
