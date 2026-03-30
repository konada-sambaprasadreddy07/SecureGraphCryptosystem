# LayerCrypt - SecureGraph Dual-Layer Encryption System

Professional MERN cybersecurity dashboard with a reversible, multi-layer encryption/decryption pipeline.

## Stack

- Frontend: React + React Router + Material UI (dark cyber theme)
- Backend: Node.js + Express
- Database: MongoDB (encryption session history)

## Routes

Frontend:

- `/encrypt` - Full 6-step encryption pipeline
- `/decrypt` - 4-step reverse decryption pipeline
- `/history` - Stored encrypted session history

Backend API:

- `POST /api/encrypt`
- `POST /api/decrypt`
- `GET /api/history`
- `GET /api/history/:id`

## Backend setup

1. Copy `backend/.env.example` to `backend/.env`.
2. Set your MongoDB connection string.
3. Install dependencies:

```bash
npm install --prefix backend
```

4. Start backend:

```bash
npm run dev:backend
```

## Frontend setup

1. Copy `frontend/.env.example` to `frontend/.env`.
2. Install dependencies:

```bash
npm install --prefix frontend
```

3. Start frontend:

```bash
npm run dev:frontend
```

## Run both

```bash
npm install
npm run dev
```

## Encryption JSON Output

`POST /api/encrypt` returns:

- `fragments`
- `permutationOrder`
- `permutedFragments`
- `evolvedKeys`
- `treeLeafHashes`
- `treeIntermediateLevels`
- `rootHash`
- `hashChain`
- `iv`
- `ciphertext`
- `blockSize`
- `numberOfBlocks`

## Decryption JSON Output

`POST /api/decrypt` returns:

- `decryptedPermutedData`
- `recoveredFragments`
- `restoredFragments`
- `originalMessage`
