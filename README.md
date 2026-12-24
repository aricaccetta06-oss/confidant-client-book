# Confidant

A demo client book for private bankers. It keeps holdings, family details, important dates and past conversations in one place, and helps a banker reach out before a date arrives.

All clients, figures and the firm "Alder & Vale" are fictional. This is a concept demo and is not approved for real client information.

## What it does

- **Coming up:** a five-week calendar, a list of upcoming dates, and a "Reach out first" list with the reason for each client.
- **Client profiles:** holdings, family, interests, conversations and follow-ups.
- **AI help:** morning summaries, meeting briefs, message drafts and questions across all clients.
- **Call notes to updates:** AI suggests changes to a client record, and the banker approves each one.
- **Portfolio talking points:** fixed limits flag large positions and high or low cash.

## Design choices

- Fixed rules, not AI, decide who comes first and which portfolio flags appear.
- AI is asked to cite the record behind each point. The page checks that the cited record exists and marks points with no valid source.
- AI cannot send messages or change records without the banker.
- An assistant view hides balances, including from the AI. This only demonstrates the idea. A real system would enforce access on a server.

## Files

- `index.html`: layout and styling
- `data.js`: fictional clients and holiday dates
- `app.js`: screens, rules and AI instructions

## Run it

Keep the three files in one folder and open `index.html` in a browser. Outside Claude, briefs, drafts and answers use simple templates, and turning call notes into updates is not available.

## How it was made

Aric set the goal, chose the features and directed the changes. Claude, an AI assistant, wrote the code.
