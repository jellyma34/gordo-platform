# GORDO

[По-русски](README.ru.md)

GORDO is a web application for tracking construction schedules, materials and tenders on real estate projects.

### Who uses this and why it matters

I maintain GORDO as its sole developer. The platform has been used at my workplace.

GORDO is designed for construction planners and project managers who need to compare a work schedule with actual progress. When the two curves overlap, it can be hard to tell which number belongs to which series. The [June chart update](https://github.com/jellyma34/gordo-platform/commit/9dbda87b60ee9f3288774a1cc6785e3669682265) places actual values above the line and planned values below it. A reviewer can use that distinction to read the chart during a progress meeting. The application also includes areas for materials and tenders, so a team can review those topics alongside the schedule.

### Explore the construction module

| View | What to check |
| --- | --- |
| [Schedule](http://localhost:3000/construction?section=gpr) | Planned and actual dates, completion and linked materials |
| [Materials](http://localhost:3000/construction?section=tmc) | Material records |
| [Tenders](http://localhost:3000/construction?section=tenders) | Tender records |

These links point to your local instance. See the [construction guide](docs/construction.md) for the task hierarchy and CSV import.

### Local setup

Use Node.js 20+, Python with a virtual environment and an empty local PostgreSQL database. Run the following in a virtual environment from the repository root. In backend/.env, set APP_ENV=dev, DATABASE_URL to the local database connection string and SECRET_KEY to a new local secret. For the first account, configure BOOTSTRAP_ADMIN_EMAIL and BOOTSTRAP_ADMIN_PASSWORD locally. Keep credentials out of Git.

```sh
python -m pip install -r backend/requirements.txt
cd backend
python -m uvicorn app.main:app --host 127.0.0.1 --port 8080
```

Check http://127.0.0.1:8080/health and http://127.0.0.1:8080/docs. In the repository root, set NEXT_PUBLIC_API_URL=http://127.0.0.1:8080 in .env.local. Open a second terminal at the root.

```sh
npm ci
npm run dev
```

Open http://localhost:3000 and sign in with your local account. See [backend notes](backend/README.md) for additional configuration.

### Maintenance and bug reports

Repository owner — [@jellyma34](https://github.com/jellyma34). [Open an issue](https://github.com/jellyma34/gordo-platform/issues/new) with the affected module, steps, expected result and actual result. Use fictional examples and remove credentials and project identifiers.

### License

The [MIT License](LICENSE) covers the original source code and documentation by @jellyma34. It excludes photos, screenshots, project data and third-party material. Third-party components retain their own licenses.
