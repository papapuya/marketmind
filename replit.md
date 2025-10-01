# Overview

This is a German-language Sales Analysis Tool (Verkaufsanalyse Tool) designed for Product Managers and Sales Analysts to perform comprehensive product performance analysis. The application processes Excel/CSV uploads containing sales data (Januar–Dezember) and automatically generates professional analysis reports with Top/Flop articles, return rates, category trends, and monthly trends.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **React with TypeScript**: Modern React application using functional components and hooks for state management
- **Vite Build System**: Fast development server with hot module replacement and optimized production builds
- **ShadCN/UI Component Library**: Professional UI components based on Radix UI primitives with Tailwind CSS styling
- **Wouter Routing**: Lightweight client-side routing solution for navigation
- **React Query**: Server state management and caching for API interactions

## Backend Architecture
- **Express.js Server**: RESTful API server handling sales data uploads, analysis calculations, and Excel export generation
- **TypeScript**: Full type safety across server-side code with shared schema validation
- **Zod Schema Validation**: Request/response validation and type inference for API endpoints
- **In-Memory Storage**: User management stored in database, uploaded sales data stored in-memory per user for fast access
- **ExcelJS**: Server-side Excel generation with professional formatting for export reports

## Design System
- **Tailwind CSS**: Utility-first CSS framework with custom design tokens
- **Data-Oriented Theme**: Modern dashboard design with color-coded insights (green for top performers, red for flops, orange for warnings)
- **Responsive Grid Layout**: Mobile-first approach with adaptive layouts across device sizes
- **Component-Based Architecture**: Reusable UI components for upload, analysis display, and export functionality

## Data Processing Pipeline

### Excel/CSV Import
- **Client-Side Parsing**: SheetJS (XLSX) library parses uploaded files in browser
- **Sheet Selection**: Automatically loads "Artikel" sheet if available, otherwise first sheet
- **Intelligent Column Mapping**: 
  - Artikelnummer: `Artikelnummer`, `SKU`, `Artikel-Nr`, `Artikel ID`
  - Produktbezeichnung: `Produktbezeichnung`, `Produktname`, `Bezeichnung`, `Titel`, `Kurzbezeichnung 1`, `Kurzbezeichnung`, `Name`
  - Produktart: `Produktart`, `Kategorie`, `Warengruppe`, `Produktkategorie` (required)
  - Optional: `Marke`, `Farbe`, `Material` for automatic name composition
- **Automatic Product Name Composition**: When Produktbezeichnung is missing, composes from Marke + Produktart + Farbe + Artikelnummer
- **Data Normalization**: 
  - Strip/trim whitespace
  - Collapse multiple spaces
  - Title case for Produktart and Farbe
  - Dedupe consecutive duplicate words
- **Data Validation**: 
  - Zod schema validation ensures correct structure and data types
  - Min 95% fill rate for required fields
  - Row-level validation with detailed error messages
- **Deduplication**: Removes duplicates by Artikelnummer + Produktbezeichnung (keeps first occurrence)
- **Capacity**: Supports up to 40,000 products per upload
- **Negative Values**: Treated as returns (Retouren), positive values as sales (Verkäufe)

### Analysis Calculations (server/services/salesAnalysis.ts)
1. **Top 10 Articles**: Ranked by total sales across all months (descending)
2. **Flop 10 Articles**: Products with exactly 0 sales
3. **Return Rate Analysis**: 
   - Formula: Retourenquote = (Retouren / (Verkäufe + Retouren)) * 100
   - All products with returns, sorted by highest return rate (max. 20)
4. **Category Trend**: Monthly sales comparison between all product categories (automatically detected from uploaded data)
5. **Month Trend**: Total sales across all products per month

### Excel Export Functionality
- **Backend Generation**: ExcelJS creates professionally formatted workbooks on server
- **5 Sheets**: Top 10 Artikel, Flop 10 Artikel, Retourenquote, Kategorie-Trend, Monats-Trend
- **Header Styling**: Color-coded headers (blue, red, orange, etc.) with bold text
- **Column Formatting**: Appropriate widths and data types for each column
- **File Download**: Browser downloads generated file directly from /api/sales/export endpoint

## API Endpoints

### Authentication Routes
- `GET /api/auth/user` - Get current authenticated user
- `GET /api/settings` - Get user settings (API keys)
- `POST /api/settings` - Update user settings

### Sales Analysis Routes
- `POST /api/sales/upload` - Upload and store sales data (validates against schema)
- `GET /api/sales/products` - Retrieve stored sales data for current user
- `GET /api/sales/analysis` - Calculate and return analysis results
- `GET /api/sales/export` - Generate and download Excel report with all analysis sheets
- `DELETE /api/sales/products` - Clear stored sales data

## Components Structure

### Frontend Components
- **SalesUpload** (client/src/components/SalesUpload.tsx):
  - File input with drag-and-drop support
  - Excel/CSV parsing with SheetJS
  - Validation and error handling
  - Upload progress and success feedback

- **SalesDashboard** (client/src/components/SalesDashboard.tsx):
  - Displays all 5 analysis sections
  - Color-coded tables (green for top, red for flop, orange for high return rates)
  - Loading states and empty state handling
  - Responsive table layouts with horizontal scroll

- **SalesExport** (client/src/components/SalesExport.tsx):
  - Export button with loading state
  - Downloads Excel file from backend endpoint
  - Filename extraction from Content-Disposition header
  - Success/error toast notifications

### Backend Services
- **salesAnalysis.ts**: All calculation logic for Top 10, Flop 10, return rates, trends
- **excelExport.ts**: ExcelJS workbook creation with formatting and styling

## External Dependencies

- **Neon Database**: PostgreSQL database service for user data and authentication (Replit Auth)
- **Drizzle ORM**: Type-safe database toolkit for PostgreSQL with schema migrations
- **SheetJS (xlsx)**: Client-side Excel/CSV file parsing for data import
- **ExcelJS**: Server-side Excel workbook generation with professional formatting
- **Radix UI Components**: Accessible, unstyled UI primitives for building the component library
- **Lucide Icons**: Modern icon library for consistent visual elements throughout the application

## Recent Changes (September 30, 2025)

### Complete Application Transformation
- **Removed**: E-Commerce Assistant features (Market Analysis with URL scraping, Buyer Personas, SEO Content)
- **Removed**: Firecrawl integration for web scraping
- **Removed**: Multi-shop analysis and comparison features
- **Added**: Sales Analysis Tool for product performance analysis
- **Added**: Excel/CSV upload with month-by-month sales data (Januar-Dez)
- **Added**: Automated calculations for Top 10, Flop 10, Return Rates, Category Trends, Month Trends
- **Added**: Professional Excel export with ExcelJS (5 sheets with formatted tables)
- **Updated**: Schema to support Artikelnummer, Produktbezeichnung, Produktart, monthly numeric values
- **Updated**: Storage layer to handle SalesProduct data type instead of ProductExtended
- **Updated**: Design guidelines for data-oriented dashboard interface
