# Progressive Card Match Game (Hardcore Edition)

An interactive, full-stack browser memory game featuring a progressive difficulty engine that dynamically scales card patterns across 500 levels, backed by structured database level tracking.

## 🚀 Tech Stack
- **Frontend:** HTML5, CSS3 (including Boxicons framework), Vanilla JavaScript (ES6+)
- **Backend Architecture:** REST API endpoints supporting user sessions and credentials validation (`http://127.0.0.1:5000`)
- **Database Management:** MySQL (manages persistent user registration, authentication states, and level checkpoints)

## ✨ Technical Features Implemented
- **Dynamic Grid Scaling:** Uses quadratic algorithmic steps to calculate grid columns and automatically resize pairs using dynamic CSS grid templates.
- **Session-Validated Level Checkpoints:** Integrates cross-origin asynchronous fetch queries (`credentials: "include"`) to pull session data, automatically blurring and locking down the game board if authentication cookies are missing.
- **Algorithmic Asset Shuffling:** Employs an automated Fisher-Yates array shuffling pass combined with dynamic image generation using algorithmic seed adjustments (`10000 + level * 5000`).
- **Persistent State Sync:** Dispatches structural JSON state payload updates to backend systems immediately upon game-level victory.

## 📁 Project Architecture Details
- `index.html` — Main gameplay canvas containing programmatic UI engines and state synchronizers.
- `styles.css` — Deployment parameters handling 3D element flipping transformations and grid responsiveness.
- `form.html` — Client registration layout managing authentication handshakes.

## 🛠️ Local Development Lifecycle

1. **Clone the Source Tree:**
   ```bash
   git clone https://github.com
   ```

2. **Initialize Database Structures:**
   - Provision a local instance of MySQL.
   - Establish a tracking schema storing user parameters, hashed credentials, and current completed game levels.

3. **Deploy the APIs:**
   - Configure your server package on port `5000`.
   - Ensure session middleware settings allow cookie persistence across localhost environments.

4. **Launch Application:**
   - Serve your web assets using a local HTTP service or direct editor extensions.
   - Authorize a user profile through the authentication gate to unblock board grid rendering.
