# Privacy Policy for Coach Argon

**Effective Date:** December 16, 2026

Coach Argon ("the Extension") is a post-game chess study and analysis tool for Chess.com. We respect your privacy and collect only the minimum data necessary to operate the extension.

## 1. Local Processing & Storage
- **Chess Engine Analysis:** Stockfish 19 evaluations, move classifications, and mistake drills run locally on your device using WebAssembly.
- **Saved Games & Settings:** Your saved game library, cross-game insights, and UI settings are stored locally in your browser via `chrome.storage` (`storage` and `unlimitedStorage`). We do not upload your saved game library to external servers.

## 2. Information Sent to External Services
- **Quota & Supporter Verification (`chess-reviewer-auth.talacdan.workers.dev`):** To manage free daily review quotas, drill bonus reviews, and optional supporter pass activations, the extension sends your public Chess.com username and, if you voluntarily enter it, your supporter email address or activation code.
- **Opening Explorer (`explorer.lichess.org`):** When you open the Opening Explorer tab, the current board position (FEN) is sent to the public Lichess Opening Explorer API to retrieve aggregate move statistics.
- **Chess.com Game Data:** On completed Chess.com game pages, the extension reads the visible game PGN, player names, and ratings to generate your local review. Coach Argon never asks for, accesses, or stores your Chess.com password or authentication cookies.

## 3. Data Sharing & Selling
We do not sell, rent, or transfer user data to third parties, advertising networks, or data brokers.

## 4. Contact
For privacy questions or data deletion requests, contact: saturninoshop.ph@gmail.com
