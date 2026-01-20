# 🫂 Event-Vista 🫂

**Event Vista** is a comprehensive, role-based event management web application that allows admins, organizers, participants, and volunteers to create, manage, and participate in events efficiently. Built with modern web technologies, it provides a seamless experience for community event management.

## 📋 Table of Contents

- [Features](#features)
- [Technologies Used](#technologies-used)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Role-Based Features](#role-based-features)
- [API Documentation](#api-documentation)
- [Contributing](#contributing)
- [License](#license)

## ✨ Features

### 🌟 Core Features

- **Multi-Role System**: Support for Admin, Organizer, Participant, and Volunteer roles
- **Event Management**: Create, edit, delete, and manage events with full CRUD operations
- **Event Registration**: Easy registration system for participants and volunteers
- **User Authentication**: Secure authentication system with Supabase integration
- **Dashboard Views**: Customized dashboards for each user role
- **Real-time Updates**: Live data synchronization using Supabase
- **Responsive Design**: Mobile-friendly interface built with Tailwind CSS
- **Modern UI/UX**: Beautiful, intuitive interface with animations and smooth transitions

### 👥 Admin Features

- **Complete User Management**
  - View all registered users
  - Manage user roles and permissions
  - User activity tracking
  - User statistics and analytics

- **Event Administration**
  - View all events across the platform
  - Edit or delete any event
  - Event approval system
  - Event categorization and filtering
  - Search functionality for events

- **Reports & Analytics**
  - User registration statistics
  - Event participation metrics
  - Category-wise event distribution
  - Registration trends and insights

- **System Settings**
  - Platform configuration
  - Category management
  - System preferences
  - Data management tools

### 🎯 Organizer Features

- **Event Creation & Management**
  - Create new events with detailed information
  - Set event date, time, and location
  - Define event categories
  - Set participant and volunteer limits
  - Edit and update event details

- **Registration Management**
  - View event registrations
  - Manage participant lists
  - Track volunteer sign-ups
  - Export registration data

- **Dashboard Analytics**
  - View created events statistics
  - Track registration numbers
  - Monitor event performance
  - View upcoming and past events

### 👤 Participant Features

- **Event Discovery**
  - Browse all available events
  - Filter events by category, date, location
  - Search for specific events
  - View event details and descriptions

- **Event Registration**
  - Register for events
  - View registered events
  - Cancel registrations
  - Receive event updates

- **Personal Dashboard**
  - View registered events
  - Track event history
  - Manage profile information
  - View upcoming events calendar

### 🤝 Volunteer Features

- **Volunteer Opportunities**
  - Browse volunteer opportunities
  - Filter by event type and date
  - View volunteer requirements
  - Sign up for volunteer positions

- **Volunteer Dashboard**
  - Track volunteer commitments
  - View assigned tasks
  - Manage volunteer schedule
  - View volunteer history

## 🛠 Technologies Used

### Frontend
- **React 18.3.1** - Modern UI library
- **TypeScript 5.5.3** - Type-safe JavaScript
- **Vite 5.4.2** - Fast build tool and dev server
- **Tailwind CSS 3.4.1** - Utility-first CSS framework
- **React Router DOM 6.22.2** - Client-side routing
- **Lucide React 0.344.0** - Beautiful icon library
- **date-fns 3.3.1** - Date utility library

### Backend & Database
- **Supabase** - Backend-as-a-Service (BaaS)
  - Authentication
  - Real-time database
  - Storage
- **Flask (Python)** - REST API server (`app.py`)
- **LocalStorage** - Client-side data persistence

### Development Tools
- **ESLint 9.9.1** - Code linting
- **TypeScript ESLint** - TypeScript-specific linting
- **PostCSS 8.4.35** - CSS processing
- **Autoprefixer** - CSS vendor prefixing

### Additional Libraries
- **clsx 2.1.0** - Conditional class names
- **Font Awesome 6.0** - Icon library
- **Animate.css 4.1.1** - CSS animations
- **Three.js** - 3D graphics (for visual effects)

## 📦 Installation

### Prerequisites

- **Node.js** (v16 or higher)
- **npm** or **yarn** package manager
- **Git** for version control

### Step-by-Step Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/arzaankhan07/Event-Vista.git
   cd Event-Vista
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   Create a `.env` file in the root directory:
   ```env
   VITE_SUPABASE_URL=your_supabase_project_url
   VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
   ```

4. **Start the development server**
   ```bash
   npm run dev
   ```

5. **Open in browser**
   Navigate to `http://localhost:5173` (or the port shown in terminal)

## ⚙️ Configuration

### Supabase Setup

1. Create a Supabase account at [supabase.com](https://supabase.com)
2. Create a new project
3. Get your project URL and anon key from Project Settings > API
4. Add them to your `.env` file
5. Set up the following database tables:

#### Events Table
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

#### Registrations Table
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

If you want to use the Flask backend:

1. Install Python dependencies:
   ```bash
   pip install flask flask-cors
   ```

2. Run the Flask server:
   ```bash
   python app.py
   ```

The Flask server will run on `http://localhost:5000`

## 🚀 Usage

### Development Mode

```bash
npm run dev
```

Starts the Vite development server with hot module replacement.

### Production Build

```bash
npm run build
```

Creates an optimized production build in the `dist` directory.

### Preview Production Build

```bash
npm run preview
```

Preview the production build locally before deploying.

### Linting

```bash
npm run lint
```

Run ESLint to check code quality and find potential issues.

## 📁 Project Structure

```
Event-Vista/
├── src/                          # React/TypeScript source files
│   ├── components/               # Reusable React components
│   │   └── Navbar.tsx           # Navigation component
│   ├── pages/                    # Page components
│   │   ├── Home.tsx             # Home page
│   │   ├── Events.tsx          # Events listing page
│   │   ├── EventDetails.tsx     # Event details page
│   │   ├── CreateEvent.tsx      # Event creation form
│   │   └── Auth.tsx            # Authentication page
│   ├── lib/                      # Library files
│   │   └── supabase.ts          # Supabase client configuration
│   ├── types/                    # TypeScript type definitions
│   │   └── index.ts             # Type interfaces
│   ├── App.tsx                  # Main App component
│   ├── main.tsx                 # Application entry point
│   └── index.css                # Global styles
├── admin.html                    # Admin dashboard (HTML version)
├── admin-panel.html             # Admin panel main page
├── admin-users.html             # User management page
├── admin-events.html            # Event management page
├── admin-reports.html           # Reports and analytics page
├── admin-settings.html          # System settings page
├── admin.js                     # Admin panel JavaScript
├── organizer-dashboard.html     # Organizer dashboard
├── participant-dashboard.html   # Participant dashboard
├── volunteer-dashboard.html      # Volunteer dashboard
├── index.html                   # Landing page
├── events.html                  # Events listing page (HTML)
├── event-details.html           # Event details page (HTML)
├── event-registration.html      # Event registration page
├── create-event.html            # Event creation page (HTML)
├── auth.html                    # Authentication page (HTML)
├── register.html                # Registration page
├── profile.html                 # User profile page
├── app.js                       # Main application JavaScript
├── auth.js                      # Authentication logic
├── register.js                  # Registration logic
├── app.py                       # Flask backend API
├── styles.css                   # Global CSS styles
├── package.json                 # Node.js dependencies
├── vite.config.ts               # Vite configuration
├── tailwind.config.js           # Tailwind CSS configuration
├── tsconfig.json                # TypeScript configuration
├── eslint.config.js             # ESLint configuration
└── README.md                    # Project documentation
```

## 👥 Role-Based Features

### 🔐 Admin Role

**Access Level**: Full system access

**Capabilities**:
- Manage all users (view, edit, delete)
- Oversee all events across the platform
- Generate comprehensive reports
- Configure system settings
- Manage event categories
- View platform-wide statistics
- Access admin panel with sidebar navigation

**Pages**:
- Admin Dashboard (`admin.html`, `admin-panel.html`)
- User Management (`admin-users.html`)
- Event Management (`admin-events.html`)
- Reports & Analytics (`admin-reports.html`)
- System Settings (`admin-settings.html`)

### 🎯 Organizer Role

**Access Level**: Event creation and management

**Capabilities**:
- Create new events
- Edit own events
- Delete own events
- View event registrations
- Manage participant lists
- Track volunteer sign-ups
- View organizer statistics

**Pages**:
- Organizer Dashboard (`organizer-dashboard.html`)
- Create Event (`create-event.html`)
- Event Details (`event-details.html`)

### 👤 Participant Role

**Access Level**: Event browsing and registration

**Capabilities**:
- Browse all available events
- Search and filter events
- Register for events
- View registered events
- Cancel registrations
- Manage profile

**Pages**:
- Participant Dashboard (`participant-dashboard.html`)
- Events Listing (`events.html`)
- Event Details (`event-details.html`)
- Profile (`profile.html`)

### 🤝 Volunteer Role

**Access Level**: Volunteer opportunity management

**Capabilities**:
- Browse volunteer opportunities
- Sign up for volunteer positions
- View assigned tasks
- Track volunteer commitments
- Manage volunteer schedule

**Pages**:
- Volunteer Dashboard (`volunteer-dashboard.html`)
- Events Listing (`events.html`)
- Event Details (`event-details.html`)

## 🔌 API Documentation

### Supabase API

The application uses Supabase for backend services:

#### Authentication
- `supabase.auth.signUp()` - User registration
- `supabase.auth.signInWithPassword()` - User login
- `supabase.auth.signOut()` - User logout

#### Events
- `supabase.from('events').select()` - Fetch events
- `supabase.from('events').insert()` - Create event
- `supabase.from('events').update()` - Update event
- `supabase.from('events').delete()` - Delete event

#### Registrations
- `supabase.from('registrations').select()` - Fetch registrations
- `supabase.from('registrations').insert()` - Create registration

### Flask API (Optional)

The Flask backend provides REST endpoints:

#### Users
- `GET /users` - Get all users
- `POST /users` - Create new user
- `GET /users/<id>` - Get user by ID
- `PUT /users/<id>` - Update user
- `DELETE /users/<id>` - Delete user

## 🎨 UI/UX Features

- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Modern Animations**: Smooth transitions and hover effects
- **Dark Mode Ready**: CSS variables for easy theme switching
- **Accessibility**: Semantic HTML and ARIA labels
- **Loading States**: User feedback during async operations
- **Error Handling**: User-friendly error messages
- **Form Validation**: Client-side validation for better UX

## 🔒 Security Features

- **Authentication**: Secure user authentication via Supabase
- **Role-Based Access Control**: Different permissions for each role
- **Data Validation**: Input validation on both client and server
- **Secure Storage**: Environment variables for sensitive data
- **CORS Protection**: Configured for secure API calls

## 🧪 Testing

Currently, the project uses manual testing. Future improvements may include:

- Unit tests with Jest/Vitest
- Integration tests
- E2E tests with Playwright/Cypress
- Component testing with React Testing Library

## 📝 Contributing

We welcome contributions! To contribute to Event-Vista:

1. **Fork the repository**
   ```bash
   git clone https://github.com/arzaankhan07/Event-Vista.git
   ```

2. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Make your changes**
   - Follow the existing code style
   - Add comments for complex logic
   - Update documentation as needed

4. **Commit your changes**
   ```bash
   git commit -m "Add: Description of your feature"
   ```

5. **Push to your fork**
   ```bash
   git push origin feature/your-feature-name
   ```

6. **Submit a Pull Request**
   - Provide a detailed description
   - Reference any related issues
   - Include screenshots if UI changes

### Contribution Guidelines

- Follow the existing code style and conventions
- Write meaningful commit messages
- Test your changes thoroughly
- Update documentation for new features
- Ensure your code passes linting (`npm run lint`)

## 📄 License

This project is licensed under the **MIT License**.

See the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **Supabase** for providing an excellent backend platform
- **React Team** for the amazing framework
- **Tailwind CSS** for the utility-first CSS framework
- **Vite** for the lightning-fast build tool
- All contributors and users of Event-Vista

## 📞 Support

For support, please open an issue on the [GitHub Issues](https://github.com/arzaankhan07/Event-Vista/issues) page.

## 🔮 Future Enhancements

- [ ] Email notifications for event updates
- [ ] Calendar integration (Google Calendar, iCal)
- [ ] Payment integration for paid events
- [ ] Social media sharing
- [ ] Event reviews and ratings
- [ ] Chat/messaging system
- [ ] Mobile app (React Native)
- [ ] Advanced analytics dashboard
- [ ] Multi-language support
- [ ] Event templates

---

Made with ❤️ by Event-Vista Contributors ❤️

**Repository**: [https://github.com/arzaankhan07/Event-Vista](https://github.com/arzaankhan07/Event-Vista)
