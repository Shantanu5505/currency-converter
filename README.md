# Currency Converter

A responsive currency-conversion interface built with React and TypeScript. The interface lets users enter an amount, choose source and target currencies, and swap the selected currencies.

## Features

- Amount input with numeric validation
- Source and target currency selectors
- Currency swap interaction
- Automatic recalculation when the amount or currencies change
- Currency flags and animated UI elements

## Technology Stack

- React
- TypeScript
- Tailwind CSS
- Framer Motion
- Lucide icons
- Reusable UI components

## Important Rate Note

The current implementation uses **hard-coded sample exchange rates** in the source code. It does not fetch live market rates. Treat the result as a demonstration only, not as a quote for an actual transaction.

## Project Status

This repository currently contains the application source in the `code` file. A conventional package manifest, dependency lockfile and documented build setup should be added before publishing reproducible installation instructions.

## Roadmap

- [ ] Integrate a trusted exchange-rate API
- [ ] Display the rate timestamp and provider
- [ ] Add loading, network-error and API-limit states
- [ ] Add unit tests for conversion calculations
- [ ] Document the full local development setup

## Author

Shantanu Dhatrak · [GitHub](https://github.com/Shantanu5505)
