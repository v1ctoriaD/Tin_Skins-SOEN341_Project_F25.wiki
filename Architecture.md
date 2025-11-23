# Architecture

## Overview  
This document outlines the high-level system structure.

## Components  
- **Frontend (React)**
- **Backend (Node.js + Prisma)**
- **Database (PostgreSQL via Supabase)**
- **External Services:** Google Maps API, QR utilities

## Data Flow  
1. User submits action via frontend  
2. Backend validates and queries DB  
3. Returns response  
4. Map and analytics integrate external services

## Deployment  
- GitHub Actions for automated workflows  
- Environment variables for API keys  
