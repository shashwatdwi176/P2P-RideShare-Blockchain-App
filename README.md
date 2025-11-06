# P2P Ridesharing (Web + Mobile PWA) with Blockchain and UPI

End-to-end peer-to-peer ridesharing app. Backend signs blockchain tx; frontend requires no MetaMask. OTP auth via phone. UPI payment via PSP simulator.

## Quick start (Docker Compose)

1. cp .env.example .env and adjust values if needed.
2. docker compose up --build -d
3. Deploy contracts: docker compose exec hardhat-node npx hardhat run scripts/deploy.ts --network localhost
4. Backend Swagger: http://localhost:8080/api/docs
5. Frontend: http://localhost:3000
6. PSP Simulator: http://localhost:4000

## Services
- backend (NestJS + TS)
- frontend (React + Vite + TS + Tailwind)
- smart-contracts (Hardhat local node)
- psp-sim (Express simulator)
- postgres, redis

## Scripts
- npm run dev (per service)
- npm run test (backend, contracts)
- scripts/e2e.sh (end-to-end happy path)

## Notes
- All blockchain interactions occur on the server via ethers.js using PRIVATE_KEY.
- OTP provider Twilio; dev fallback logs OTP.
- See docs/architecture.md and docs/api-spec.yaml
# P2P-RideShare-Blockchain-App
