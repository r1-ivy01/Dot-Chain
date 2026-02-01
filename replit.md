# Evidence Registry

## Overview

A blockchain-based digital evidence management system for securely storing and verifying video evidence integrity. The application allows users to upload video files, compute SHA-256 hashes, register them on a local Ethereum blockchain, and later verify that files haven't been tampered with by comparing current hashes against the blockchain record.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Routing**: Wouter (lightweight React router)
- **State Management**: TanStack React Query for server state
- **Styling**: Tailwind CSS with shadcn/ui component library
- **Animations**: Framer Motion for page transitions and micro-interactions
- **Build Tool**: Vite with hot module replacement

The frontend follows a page-based architecture with three main routes:
- Dashboard (`/`) - Lists all registered evidence
- Upload (`/upload`) - File upload and blockchain registration
- Verify (`/verify`) - Verify file integrity against blockchain records

### Backend Architecture
- **Runtime**: Node.js with Express
- **Language**: TypeScript (ESM modules)
- **API Pattern**: REST endpoints under `/api`
- **File Handling**: Multer for multipart file uploads (50MB limit)
- **Build**: esbuild for production bundling

Key server components:
- `server/routes.ts` - API route handlers for evidence CRUD operations
- `server/storage.ts` - Database abstraction layer
- `server/db.ts` - PostgreSQL connection via Drizzle ORM

### Data Storage
- **Database**: PostgreSQL with Drizzle ORM
- **Schema Location**: `shared/schema.ts`
- **Migrations**: `drizzle-kit push` for schema synchronization

Evidence table stores:
- `evidenceId` - Unique identifier
- `filename` - Original file name
- `fileHash` - SHA-256 hash of file contents
- `txHash` - Blockchain transaction hash
- `blockTimestamp` - Timestamp from blockchain
- `createdAt` - Database insertion time

### Blockchain Integration
- **Smart Contract**: Solidity (`contracts/EvidenceRegistry.sol`)
- **Network**: Local Hardhat node (port 8545)
- **Library**: ethers.js for contract interaction
- **Contract Address**: Stored in `deployed_address.json`

The smart contract provides:
- `registerEvidence(evidenceId, hash)` - Store hash on-chain
- `getEvidence(evidenceId)` - Retrieve stored hash for verification
- Event emission for audit trail

### API Contract
Shared type definitions in `shared/routes.ts` define:
- Request/response schemas using Zod
- Evidence list, get, upload, and verify endpoints
- Standardized error response formats

## External Dependencies

### Database
- PostgreSQL (via `DATABASE_URL` environment variable)
- Drizzle ORM for queries and schema management
- `connect-pg-simple` for session storage

### Blockchain
- Hardhat local development network
- ethers.js v6 for Ethereum interactions
- Contract compiled artifacts in `artifacts/` directory

### Third-Party Libraries
- **UI Components**: Full shadcn/ui component suite (Radix primitives)
- **File Hashing**: Node.js `crypto` module (SHA-256)
- **Date Formatting**: date-fns
- **Form Validation**: Zod with drizzle-zod integration