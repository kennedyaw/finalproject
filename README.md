# Near-Earth Asteroid Tracker ☄

**Live site:** https://asteroid-tracker-750l.onrender.com

I made this because NASA tracks every asteroid that passes close to Earth, but all of that information is buried in big JSON feeds made for developers. Also, it seems like the information is always found out by the public after the fact, and many people don't know in the moment if something is going to pass by Earth. I wanted one simple page where students, teachers, and just anyone who's into space can see what's flying past Earth this week, how big it is, and whether NASA calls it "potentially hazardous," without digging through code.

(Free hosting falls asleep/goes inactive when nobody's using it, so the first visit can take about a minute to load.)

## What you can do on it

- **See this week's asteroids.** Every close approach from Monday to Sunday, sorted by date, with how close it gets (in miles) and how big it is (in meters)
- **Flip "Hazardous only."** This shows just the asteroids NASA labels potentially hazardous. They're also marked with a coral card and a badge, so you don't have to rely on color.
- **Click "View details."** You get the asteroid's speed, brightness (magnitude), orbit class, and a link to NASA JPL's page for it.
- **Compare sizes.** A chart puts the five biggest asteroids this week next to the Statue of Liberty, a football field, the Eiffel Tower, and the Empire State Building.
- **Make an asteroid bigger.** Drag the slider from 1 m to 100,000 m and watch it grow and see what it's bigger than. "Try this week's biggest rock" jumps to the largest real one.
- **Learn more from NASA.** Real asteroid images and videos from NASA's Image and Video Library, with filters for images or videos.

A quick side note on words: Even though they're casually used interchangeably, an **asteroid** is a rock in space. A **meteor** has a streak of light when a piece burns up in Earth's atmosphere. Everything this site tracks is an asteroid. The fiery look on the graphics is just for fun.

## Where the data comes from

- **NASA NeoWs** (Near Earth Object Web Service, https://api.nasa.gov): this week's asteroids, plus each asteroid's orbit class. Needs a free API key.
- **NASA Image and Video Library** (https://images.nasa.gov): the images and videos section. No key needed.

The site doesn't call NASA every time someone visits. It saves NASA's data in a small database and only asks again when it's old: every 6 hours for asteroids, once a day for images and videos. If NASA is down, the site keeps showing the last saved data with a note, instead of crashing.

## How to run it on your own computer:

You need Python 3 and git.

```bash
git clone https://github.com/kennedyaw/finalproject.git
cd finalproject
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env               # then open .env and paste in your NASA key
python app.py
```

Then open **http://127.0.0.1:5000**.

- Get a free NASA key at https://api.nasa.gov. `DEMO_KEY` works too, but it only allows about 30 requests an hour.
- **On a Mac, use `127.0.0.1`, not `localhost`.** I learned this the hard way: `localhost:5000` can open AirPlay instead of the app.
- Press **Ctrl+C** in the terminal to stop it.

Other helpful commands:

- `python -m pytest -q` runs the 14 tests. They use fake NASA data, so they work offline, including tests for NASA being down.
- `flask --app app refresh` pulls this week's asteroids from NASA right now.
- Add `?today=2026-11-02` to the URL to look at a different week.

## How the code is organized

```
app.py               Flask routes: /asteroids, /asteroids/<id>, /asteroids/chart-data, /media
nasa.py              Talks to both NASA APIs and decides when the saved data is too old
db.py                The database (SQLite on my computer and on Render) and the tables
templates/index.html The page: list, detail view, chart, slider, NASA media, galaxy header
static/app.js        Gets data from the routes and draws the cards, chart, slider, and media
static/style.css     How everything looks, including the phone layout
tests/test_app.py    Tests with fake NASA data
render.yaml          Settings for deploying on Render
```

## The database

| Table | What it saves |
| --- | --- |
| `asteroids` | One row per close approach: name, size, hazardous or not, date, miss distance, speed. The key is the asteroid's id plus the date, because the same asteroid can pass more than once. |
| `asteroid_details` | Each asteroid's orbit class. It isn't in NASA's weekly feed, so it's looked up the first time someone opens that asteroid. |
| `fetch_log` | When each week was last pulled from NASA, and whether it worked. |
| `nasa_media` | The images and videos for the "Learn more from NASA" section. |

There's accounts and no personal data used so you just have to visit the page.

## Deploying it

It's hosted on Render's free plan. In Render: **New → Blueprint**, pick this repo (it reads `render.yaml`), and paste a NASA key for `NASA_API_KEY`. Leave `DATABASE_URL` blank to use SQLite. If Render restarts and wipes the file, the app just pulls fresh data from NASA again.

## What I'd add next

- Export the week's close approaches to your calendar (an `.ics` file)
- An interactive 3D view of an asteroid's orbit
- Switching between miles and kilometers

## Built with AI help

I used AI tools (Claude and Gemini) while building this. My final writeup explains what they generated and what I did and changed myself.
