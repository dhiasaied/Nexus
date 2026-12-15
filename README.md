# NEXUS Humanoid Robotics

> A futuristic website for a fictional humanoid robotics brand.

## Overview

NEXUS is a multi-page website that presents a fictional family of humanoid robots through interactive 3D scenes, technical content and an online shop interface.

The robots, specifications, authentication and orders are creative demonstrations. The project contains no server, payment processor or real robotics SDK.

## Project Objectives

- Make advanced robotics visually accessible.
- Present product variants through interactive 3D.
- Explain the main technology areas clearly.
- Demonstrate a consistent commercial website design.

## Features

### Robots

- Procedural Three.js humanoid on the home page
- PRIME, APEX and CORE visual variants
- 3D inspection modes for rotation, X-ray, torque and temperature
- Comparison of robot specifications

### Technology

- Artificial intelligence, vision, navigation and sensor sections
- Illustrative Python, ROS 2 and C++ code tabs
- Telemetry-inspired visualisations

### Shop

- Product search, category filters and price slider
- TND, EUR and BTC display conversion
- In-page cart with quantities and subtotal

### Account

- Login, registration and password recovery interfaces
- Password strength and confirmation checks

## Technologies Used

| Technology | Usage |
|---|---|
| HTML5 | Multi-page structure |
| Tailwind CSS (CDN) | Layout and design system |
| CSS3 | Shared animation and reduced motion |
| JavaScript | Shop, forms and page interactions |
| Three.js r125 (CDN) | 3D robot scenes |
| Space Grotesk, Manrope and JetBrains Mono | Typography |
| Material Symbols | Interface icons |

## UI/UX Design

NEXUS uses graphite surfaces `#111319` and electric cyan `#00F0FF` to suggest precision and advanced engineering. Technical labels, measured spacing and luminous details accompany the robots without hiding essential information.

## Project Architecture

The project is a static multi-page website. Interactive scenes and page logic are placed directly in the relevant HTML files. `animations.css` provides shared transitions, reveal effects and reduced-motion rules. Cart information remains on its page and is not saved.

## Installation

No package installation or build step is required. You need a modern browser with WebGL support and an internet connection for CDN resources.

```bash
git clone https://github.com/dhiasaied/Nexus.git
cd Nexus
```

## Getting Started

Open `index.html` directly, or use a local static server:

```bash
python -m http.server 8080
```

Then visit `http://localhost:8080`.

## Project Structure

```text
Nexus/
├── index.html                                 # Home page and interactive humanoid
├── Robot.html                                 # Robot range and 3D inspection
├── technology.html                            # Technology presentation
├── Shop.html                                  # Product catalogue and cart
├── login.html, register.html                  # Account access
├── forgot_password.html, reset_password.html  # Password recovery
├── assets/css/animations.css                  # Shared animation
└── assets/img/                                # Logo and product images
```

## Configuration

No environment file or API key is required. Visual tokens are embedded in the Tailwind configuration of each page. Product information and currency conversion are defined in `Shop.html`.

## Screenshots & Preview

Screenshots have not been added to this repository yet. To preview the project, run it locally as described in [Getting Started](#getting-started).

## Video Presentation

No video presentation is currently available for this project.

## Performance & Optimization

- The website has no framework runtime or compilation step.
- Shared animations are kept in one stylesheet.
- Intersection observers activate reveal effects when content becomes visible.
- Reduced-motion preferences are respected.

## Responsive Design

Tailwind responsive classes adapt navigation, product grids, specifications and account forms to different screen sizes. The 3D experience performs best on devices with WebGL support.

## Security

Authentication, single sign-on, security keys and purchases are simulated. No form data is sent to a server, and real credentials should not be entered. A production site requires secure server-side accounts and payment processing.

## Future Improvements

- Connect the catalogue to an API.
- Save the cart between pages and visits.
- Integrate secure accounts and checkout.
- Compile Tailwind and host essential assets locally.

## Author

**Dhia Eddine Saied** - Full Stack Developer and UI/UX Designer

- GitHub: [@dhiasaied](https://github.com/dhiasaied)
- LinkedIn: [saied-dhia](https://www.linkedin.com/in/saied-dhia/)
- TikTok: [@devdhia](https://www.tiktok.com/@devdhia)

## License

© Dhia Eddine Saied — All Rights Reserved.
