# Biashara Assistant Bot

> A multi-industry WhatsApp AI assistant platform for Kenyan businesses. One platform, shared infrastructure, industry-specific flows.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0+-blue.svg)](https://www.typescriptlang.org/)
[![Node.js](https://img.shields.io/badge/Node.js-20+-green.svg)](https://nodejs.org/)

## ðŸŽ¯ Overview

Biashara Assistant is a WhatsApp-first AI platform that helps Kenyan businesses (salons, clinics, schools, hotels, real estate, churches) automate customer conversations while maintaining trust through human escalation. Built with research-grade logging for academic study.

### Core Principle

**You are not building 7 bots. You are building 1 platform with:**
- Shared infrastructure
- Shared conversation engine  
- Industry-specific configs, flows, and rules

## âœ¨ Key Features (Phase 1)

### For Businesses
- âœ… **Own WhatsApp Number** - Each business uses their own WhatsApp Business number
- âœ… **Instant AI Replies** - Fast, natural language responses
- âœ… **Human Escalation** - WhatsApp alerts to owner's personal number when needed
- âœ… **Manual Override** - Reply manually without AI interference
- âœ… **Explicit Resume** - Control when AI takes over again
- âœ… **Business Dashboard** - View conversations, appointments, escalations

### For Platform
- âœ… **Multi-Tenant** - Isolated data per business
- âœ… **Master Dashboard** - Platform oversight and metrics
- âœ… **Research Logging** - Structured, anonymized logs for research
- âœ… **Industry Flows** - Config-driven flows for 6+ industries

## ðŸ—ï¸ Architecture

### Core Design Principles

1. **Every business is isolated** - Complete data separation
2. **WhatsApp is primary interface** - No web app required for customers
3. **AI handles speed, humans handle trust** - Escalation is first-class
4. **Escalation reaches owner immediately** - WhatsApp-first notifications
5. **Dashboards are for visibility, not urgency** - WhatsApp handles urgent matters
6. **Everything is logged for research** - Structured, research-grade data

### Supported Industries

- ðŸ’‡ **Salon/Barbershop** - Booking with payment instructions
- ðŸ¥ **Clinic** - Scheduling (no diagnosis)
- ðŸ˜ï¸ **Real Estate** - Lead qualification
- ðŸŽ“ **School** - Inquiry handling
- ðŸ¨ **Hotel** - Request â†’ staff confirmation
- â›ª **Church** - Information & engagement

## ðŸ› ï¸ Tech Stack

### Backend
- **Runtime**: Node.js 20+ with TypeScript
- **Framework**: Express.js / Fastify
- **Database**: PostgreSQL with Prisma ORM
- **WhatsApp**: Meta WhatsApp Cloud API
- **AI**: OpenAI API / Anthropic Claude
- **Queue**: BullMQ with Redis
- **Logging**: Winston (structured JSON)

### Frontend
- **Framework**: Next.js 14+ (App Router)
- **UI**: shadcn/ui + Tailwind CSS
- **State**: React Query (TanStack Query)
- **Charts**: Recharts

### Infrastructure
- **Monorepo**: Turborepo
- **Package Manager**: pnpm
- **CI/CD**: GitHub Actions
- **Hosting**: Railway / Render / AWS

## ðŸ“ Project Structure

```
biashara-assistant-bot/
â”œâ”€â”€ apps/
â”‚   â”œâ”€â”€ api/              # Backend API (Express/Fastify)
â”‚   â””â”€â”€ admin/            # Dashboard frontend (Next.js)
â”œâ”€â”€ packages/
â”‚   â”œâ”€â”€ core/             # Shared business logic
â”‚   â”œâ”€â”€ ai/               # AI utilities
â”‚   â”œâ”€â”€ config/           # Industry configs
â”‚   â”œâ”€â”€ database/         # Prisma schema
â”‚   â””â”€â”€ utils/            # Shared utilities
â”œâ”€â”€ docs/                 # Documentation
â”‚   â”œâ”€â”€ planning/         # Original planning docs
â”‚   â””â”€â”€ project-plan/     # Implementation plans
â””â”€â”€ scripts/              # Admin & research scripts
```

## ðŸš€ Getting Started

### Prerequisites

- Node.js 20+
- pnpm 8+
- PostgreSQL 15+
- Redis (for job queue)

### Installation

```bash
# Clone the repository
git clone https://github.com/thelewisndegwa/biashara-assistant-bot.git
cd biashara-assistant-bot

# Install dependencies
pnpm install

# Set up environment variables
cp .env.example .env
# Edit .env with your configuration

# Set up database
pnpm --filter database prisma migrate dev

# Start development servers
pnpm dev
```

### Environment Variables

See `.env.example` for required variables:

- `DATABASE_URL` - PostgreSQL connection string
- `REDIS_URL` - Redis connection string
- `WHATSAPP_ACCESS_TOKEN` - Meta WhatsApp API token
- `WHATSAPP_PHONE_NUMBER_ID` - WhatsApp Business phone number ID
- `OPENAI_API_KEY` - OpenAI API key (or Anthropic)
- `JWT_SECRET` - Secret for JWT authentication

## ðŸ“– Documentation

- [Architecture Overview](docs/planning/architecture.txt)
- [Phase 1 Goals](docs/planning/phase-1-goals.txt)
- [Project Plan](docs/project-plan/)
- [API Design](docs/project-plan/06-api-design.txt)
- [Development Workflow](docs/project-plan/05-development-workflow.txt)

## ðŸ§ª Development

### Running Locally

```bash
# Start all services
pnpm dev

# Run specific app
pnpm --filter api dev
pnpm --filter admin dev

# Run tests
pnpm test

# Type checking
pnpm type-check

# Linting
pnpm lint
```

### Database Migrations

```bash
# Create migration
pnpm --filter database prisma migrate dev

# Generate Prisma client
pnpm --filter database prisma generate
```

## ðŸ“Š Research & Logging

This platform includes research-grade logging for academic study:

- **Message Logs** - All inbound/outbound messages
- **Conversation State Events** - State transitions
- **Action Events** - Bookings, escalations, etc.
- **AI Events** - AI decisions and confidence scores
- **Anonymized Exports** - Privacy-compliant research data

See [Logging Architecture](docs/planning/logging-architecture.txt) for details.

## ðŸ—ºï¸ Roadmap

### Phase 1 (Current) - Foundation
- âœ… Multi-tenant core
- âœ… WhatsApp integration
- âœ… Conversation engine
- âœ… Industry flows (6 industries)
- âœ… Escalation system
- âœ… Dashboards
- âœ… Reminders
- âœ… Research logging

### Phase 2 - Power Features
- Custom scripts
- Scheduled messages
- Approved broadcasts
- Contact tagging

### Phase 3 - Advanced
- Segmented campaigns
- Multi-staff notifications
- AI-suggested scripts
- Analytics-driven messaging

## ðŸ¤ Contributing

Contributions are welcome! Please read our contributing guidelines first.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## ðŸ“ License

This project is licensed under the MIT License - see the LICENSE file for details.

## ðŸ™ Acknowledgments

- Meta WhatsApp Cloud API
- OpenAI / Anthropic for AI capabilities
- The Kenyan business community for inspiration

## ðŸ“§ Contact

- GitHub: [@thelewisndegwa](https://github.com/thelewisndegwa)
- Website: [Biashara Assistant](https://github.com/thelewisndegwa/biashara-assistant-site)

---

**Built with â¤ï¸ for Kenyan businesses**
