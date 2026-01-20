# 🫂 Event-Vista 🫂

Event Vista is a web app I built for managing community events. It's got different roles (admin, organizer, participant, volunteer) so everyone can do their thing. Whether you're organizing a local meetup or just want to find cool events to join, this should help.

## What's This About?

Basically, it's a platform where people can create events, sign up for them, and manage everything in between. I started this because I wanted something simple but powerful for community event management. It uses React on the frontend and Supabase for the backend - pretty standard stack these days.

## Features

### The Basics

- **Different user roles** - Admins, organizers, participants, and volunteers all get their own dashboards
- **Event management** - Create, edit, delete events. Pretty straightforward stuff
- **Registration system** - People can sign up for events or volunteer positions
- **Authentication** - Using Supabase for login/signup (no need to build auth from scratch)
- **Real-time updates** - Data syncs automatically thanks to Supabase
- **Responsive design** - Works on your phone, tablet, or desktop
- **Nice UI** - I tried to make it look good with Tailwind CSS and some animations

### Admin Stuff

If you're an admin, you can:
- See all users and manage them
- View and edit any event on the platform
- Check out reports and analytics
- Configure system settings
- Manage event categories
- Basically control everything

The admin panel has separate pages for users, events, reports, and settings. It's got a sidebar navigation that makes it easy to jump around.

### Organizer Features

Organizers can:
- Create new events with all the details
- Edit their own events
- See who's registered
- Track volunteer sign-ups
- View stats about their events

You get your own dashboard where you can see all the events you've created and how they're doing.

### Participant Features

As a participant, you can:
- Browse all available events
- Search and filter events (by category, date, location, etc.)
- Register for events
- See what events you've signed up for
- Cancel registrations if needed
- Update your profile

Pretty much everything you'd expect from an event platform.

### Volunteer Features

Volunteers get:
- A list of volunteer opportunities
- Ability to sign up for volunteer positions
- Dashboard to track their commitments
- View assigned tasks
- Manage their volunteer schedule

## Tech Stack

Here's what I used to build this:

**Frontend:**
- React 18.3.1 - For the UI components
- TypeScript 5.5.3 - Because JavaScript errors at runtime are annoying
- Vite 5.4.2 - Super fast dev server and build tool
- Tailwind CSS 3.4.1 - Makes styling way easier
- React Router 6.22.2 - For navigation between pages
- Lucide React - Nice icons
- date-fns - For handling dates (way better than native Date)

**Backend:**
- Supabase - Handles authentication, database, and real-time stuff
- Flask (Python) - There's a simple REST API in `app.py` if you want to use it
- LocalStorage - Used for some client-side data persistence

**Dev Tools:**
- ESLint - Keeps the code clean
- TypeScript ESLint - TypeScript-specific linting
- PostCSS & Autoprefixer - CSS processing

**Other Libraries:**
- Font Awesome - More icons
- Animate.css - Some CSS animations
- Three.js - Added some 3D effects on the landing page (because why not)

## Getting Started

### What You Need

- Node.js (v16 or higher should work)
- npm (comes with Node.js)
- Git

### Installation Steps

1. Clone the repo:
   ```bash
   git clone https://github.com/arzaankhan07/Event-Vista.git
   cd Event-Vista
   ```

2. Install the dependencies:
   ```bash
   npm install
   ```

3. Set up your environment variables. Create a `.env` file in the root:
   ```env
   VITE_SUPABASE_URL=your_supabase_project_url
   VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
   ```

4. Start the dev server:
   ```bash
   npm run dev
   ```

5. Open your browser and go to `http://localhost:5173` (or whatever port Vite shows you)

That's it! The app should be running.

## Setting Up Supabase

You'll need a Supabase account to use the backend features:

1. Sign up at [supabase.com](https://supabase.com) (it's free)
2. Create a new project
3. Go to Project Settings > API and grab your project URL and anon key
4. Put them in your `.env` file

Then you'll need to create these tables in your Supabase database:

**Events table:**
```sql
CREATE TABLE events (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  title TEXT NOT NULL,
  description TEXT,
  location TEXT NOT NULL,
  date TIMESTAMP WITH TIME ZONE NOT NULL,
  organizer_id UUID REFERENCES auth.users(id),
  volunteer_slots INTEGER DEFAULT 0,
  available_slots INTEGER NOT NULL,
  is_paid BOOLEAN DEFAULT false,
  price DECIMAL(10,2),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

**Registrations table:**
```sql
CREATE TABLE registrations (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  event_id UUID REFERENCES events(id) ON DELETE CASCADE,
  user_id UUID REFERENCES auth.users(id),
  role TEXT CHECK (role IN ('attendee', 'volunteer')),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### Flask Backend (Optional)

There's also a Flask backend in `app.py` if you want to use it instead. To run it:

1. Install Python dependencies:
   ```bash
   pip install flask flask-cors
   ```

2. Run it:
   ```bash
   python app.py
   ```

It'll start on `http://localhost:5000`. Honestly, I mostly use Supabase, but the Flask API is there if you need it.

## How to Use

### Development

Just run:
```bash
npm run dev
```

This starts Vite with hot reload, so your changes show up instantly.

### Building for Production

```bash
npm run build
```

This creates an optimized build in the `dist` folder. You can preview it with:
```bash
npm run preview
```

### Linting

```bash
npm run lint
```

Run this to check for code issues. It'll catch most problems before they become bugs.

## Project Structure

Here's how the code is organized:

```
Event-Vista/
├── src/                          # React/TypeScript code
│   ├── components/               # Reusable components
│   │   └── Navbar.tsx           # The navigation bar
│   ├── pages/                    # Page components
│   │   ├── Home.tsx             # Landing page
│   │   ├── Events.tsx          # Events list
│   │   ├── EventDetails.tsx     # Event detail view
│   │   ├── CreateEvent.tsx      # Create event form
│   │   └── Auth.tsx            # Login/signup
│   ├── lib/
│   │   └── supabase.ts          # Supabase config
│   ├── types/
│   │   └── index.ts             # TypeScript types
│   ├── App.tsx                  # Main app component
│   ├── main.tsx                 # Entry point
│   └── index.css                # Global styles
├── admin.html                    # Admin dashboard (HTML version)
├── admin-panel.html             # Main admin page
├── admin-users.html             # User management
├── admin-events.html            # Event management
├── admin-reports.html           # Analytics
├── admin-settings.html          # Settings
├── admin.js                     # Admin panel logic
├── organizer-dashboard.html     # Organizer view
├── participant-dashboard.html   # Participant view
├── volunteer-dashboard.html     # Volunteer view
├── index.html                   # Landing page
├── events.html                  # Events page (HTML)
├── event-details.html           # Event details (HTML)
├── event-registration.html      # Registration page
├── create-event.html            # Create event (HTML)
├── auth.html                    # Auth page (HTML)
├── register.html                # Registration
├── profile.html                 # User profile
├── app.js                       # Main JS logic
├── auth.js                      # Auth logic
├── register.js                  # Registration logic
├── app.py                       # Flask API
├── styles.css                   # Global CSS
├── package.json                 # Dependencies
├── vite.config.ts               # Vite config
├── tailwind.config.js           # Tailwind config
├── tsconfig.json                # TypeScript config
└── eslint.config.js             # ESLint config
```

Note: There are both React components (in `src/`) and HTML files. The HTML files are there for the traditional pages, while the React app handles the more dynamic parts. It's a bit of a hybrid setup, but it works.

## User Roles Explained

### Admin

Full access to everything. You can manage users, events, view reports, and change settings. The admin panel has a sidebar with links to all the different sections.

**Pages:**
- `admin.html` / `admin-panel.html` - Main dashboard
- `admin-users.html` - User management
- `admin-events.html` - Event management
- `admin-reports.html` - Reports and analytics
- `admin-settings.html` - System settings

### Organizer

Can create and manage your own events. You get a dashboard showing your events, registrations, and stats.

**Pages:**
- `organizer-dashboard.html` - Your dashboard
- `create-event.html` - Create new events
- `event-details.html` - View/edit event details

### Participant

Browse events and register for them. Simple as that.

**Pages:**
- `participant-dashboard.html` - Your dashboard
- `events.html` - Browse events
- `event-details.html` - Event details
- `profile.html` - Your profile

### Volunteer

Find volunteer opportunities and sign up for them.

**Pages:**
- `volunteer-dashboard.html` - Your dashboard
- `events.html` - Browse opportunities
- `event-details.html` - Event details

## API Stuff

### Supabase

The app uses Supabase for most backend operations:

**Authentication:**
- `supabase.auth.signUp()` - Register new users
- `supabase.auth.signInWithPassword()` - Login
- `supabase.auth.signOut()` - Logout

**Events:**
- `supabase.from('events').select()` - Get events
- `supabase.from('events').insert()` - Create event
- `supabase.from('events').update()` - Update event
- `supabase.from('events').delete()` - Delete event

**Registrations:**
- `supabase.from('registrations').select()` - Get registrations
- `supabase.from('registrations').insert()` - Register for event

### Flask API

The Flask backend (`app.py`) has these endpoints:

- `GET /users` - Get all users
- `POST /users` - Create user
- `GET /users/<id>` - Get user by ID
- `PUT /users/<id>` - Update user
- `DELETE /users/<id>` - Delete user

## UI/UX Notes

- **Responsive** - Works on all screen sizes
- **Animations** - Some smooth transitions and hover effects
- **Dark mode ready** - CSS variables make it easy to add dark mode later
- **Accessible** - Tried to use semantic HTML and proper ARIA labels
- **Loading states** - Shows feedback when things are loading
- **Error handling** - Tries to show helpful error messages

## Security

- Authentication handled by Supabase (they know what they're doing)
- Role-based access control - different permissions for each role
- Input validation on both client and server
- Environment variables for sensitive stuff (don't commit your `.env` file!)
- CORS configured properly

## Testing

Right now I'm doing manual testing. Would love to add automated tests eventually (Jest, React Testing Library, maybe Playwright for E2E), but that's a future improvement.

## Contributing

Contributions are welcome! Here's how:

1. Fork the repo and clone it
2. Create a branch for your feature: `git checkout -b feature/your-feature-name`
3. Make your changes (try to follow the existing code style)
4. Commit with a clear message: `git commit -m "Add: your feature description"`
5. Push to your fork: `git push origin feature/your-feature-name`
6. Open a pull request

A few tips:
- Keep your code style consistent with the rest of the project
- Write meaningful commit messages
- Test your changes
- Update docs if you add new features
- Run `npm run lint` before submitting

## License

MIT License - do whatever you want with it.

## Thanks

Shoutout to:
- Supabase for making backend stuff way easier
- The React team for an awesome framework
- Tailwind CSS for making styling less painful
- Vite for being ridiculously fast
- Everyone who's contributed or used this project

## Need Help?

If you run into issues, open an issue on GitHub. I'll try to help when I can.

## Future Plans

Things I'd like to add eventually:
- Email notifications for event updates
- Calendar integration (Google Calendar, iCal)
- Payment integration for paid events
- Social media sharing
- Event reviews and ratings
- Chat/messaging system
- Mobile app (maybe React Native)
- Better analytics dashboard
- Multi-language support
- Event templates

---

Made with ❤️ by Event-Vista Contributors ❤️

**Repo**: [https://github.com/arzaankhan07/Event-Vista](https://github.com/arzaankhan07/Event-Vista)
