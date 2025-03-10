# Changelog

All notable changes to this project will be documented in this file.

## Project Description

This project is an Evidence Library platform that provides a comprehensive collection of research resources. It features AI-powered search and analysis capabilities, accessibility enhancements, internationalization support, and user collection management. The platform aims to make research content more discoverable, accessible, and useful for researchers, educators, and policymakers.

## [1.0.0-beta]


### ♿ Accessibility

- Update GenerativeModal to use UI translations for delete button aria-label _(2025-02-19)_

- Add localized aria-labels and translations across components _(2025-02-10)_

- Refactor Profile page with responsive design and improved accessibility _(2025-01-30)_

- Refactor EvidenceLibrary component with improved accessibility and styling _(2025-01-30)_

- Enhance GenericHeader close button accessibility with aria-hidden _(2025-01-30)_

- Improve YearPicker accessibility with aria-label _(2025-01-30)_

- Improve EvidenceLibrary accessibility with skip link to filters _(2025-01-29)_

- Removed unnecessary aria-labels _(2025-01-29)_

- Enhanced Navbar accessibility, added labels for landmarks _(2025-01-29)_

- Improve accessibility for skip navigation links

- Wrapped skip navigation links in a semantic nav element
- Added aria-label to provide context for screen readers
- Maintained existing focus and visibility styles _(2025-01-29)_

- Add aria label to preferences button in ItemControls

- Improved accessibility by adding descriptive aria-label to the preferences button
- Enhances screen reader comprehension of the button's purpose _(2025-01-29)_

- Improve accessibility and semantics in PreferencesModal

- Added semantic ul and li elements to PreferencesModal configuration list
- Enhanced screen reader comprehension and HTML structure _(2025-01-29)_

- Add aria label to CollectionsList aside element

- Improved accessibility by adding descriptive aria-label to the collections sidebar
- Enhances screen reader comprehension of the component's purpose _(2025-01-29)_

- Refactor UI components with semantic HTML and improved accessibility

- Replaced generic div elements with semantic HTML tags (li, p, span, h3, etc.)
- Enhanced accessibility by using more meaningful HTML elements
- Updated item rendering to use React.createElement for flexible element generation
- Improved print and screen-specific styling
- Sanitized and formatted content rendering in various components _(2025-01-28)_

- Replace Next.js Link with anchor tags in Base component skip links

- Converted skip links from Next.js Link to standard HTML anchor tags
- Maintained existing accessibility and styling for skip links
- Ensures proper functionality of skip navigation for keyboard users _(2025-01-28)_

- Enhance accessibility with aria-labels and semantic HTML improvements

- Added aria-label to delete history item button in GenerativeModal
- Removed unnecessary blank line in GenericHeader component
- Converted ResourcesList to use semantic ul element
- Replaced div with section in ResourcesView for improved semantics _(2025-01-27)_

- Improve Resource component semantics and structure

- Converted Resource component to use semantic HTML list item (li)
- Restructured content within an article element for better semantics
- Updated heading level from h1 to h2
- Enhanced ResourceData with time element and datetime attribute
- Refined component layout and removed unnecessary flex gap _(2025-01-27)_

- Add skip links for improved web accessibility

- Introduced skip links to main content and footer for keyboard navigation
- Used Next-intl translations for link text
- Implemented focus and visibility styles for skip links
- Maintained existing layout and styling of the Base component _(2025-01-27)_

- Improve Navbar accessibility and semantic HTML structure

- Replaced div elements with semantic HTML tags (header, nav, ul, li)
- Added aria-labels and aria-hidden attributes for better screen reader support
- Enhanced theme switcher and language switcher with improved accessibility
- Maintained existing styling and functionality while improving semantic markup _(2025-01-27)_

- Improve PageContainer accessibility with focus outline

- Added focus:outline-none to the main element to enhance keyboard navigation
- Maintained existing layout and styling properties
- Ensures consistent page container behavior across different interaction modes _(2025-01-27)_

- Added aria-labels to buttons and interactive elements for better screen reader support _(2025-01-27)_

- Enhance PageContainer with improved styling and accessibility

- Added Tailwind Merge for dynamic className handling
- Introduced an id attribute for improved accessibility
- Updated padding and overflow properties for better layout consistency
- Maintained existing responsive design principles _(2025-01-27)_

- Enhance ChatModal functionality with input focus management

- Added a reference to the input element in ChatModal using `useRef` to manage focus.
- Implemented an `onFinish` callback that focuses the input field after a message is sent, improving user experience during chat interactions.

These changes aim to streamline user interactions within the chat modal by ensuring the input field is readily accessible after sending messages. _(2025-01-22)_

- Enhance localization files with Zotero integration features

- Added new keys for "Open in Zotero" and "View on Zotero.org" buttons across multiple language files.
- Included toggle labels and descriptions for these buttons to improve user interaction and accessibility.
- Updated the BibTeX description in all language files to maintain consistency.

These changes aim to enhance the user experience by providing direct access to Zotero functionalities within the application. _(2025-01-19)_

- Refactor EvidenceLibrary component layout for improved UI consistency

This commit reorganizes the layout of the EvidenceLibrary component by adjusting the placement of the SortComponent and enhancing the structure of the Card and Button elements. The changes improve the overall user interface, ensuring a more cohesive design and better accessibility of the view options (list and grid). Additionally, the Switch component for toggling the abstract state is now more clearly integrated within the layout. _(2025-01-10)_

- Refactor LikeButton component to use forwardRef and improve accessibility

This commit updates the LikeButton component to utilize React's forwardRef, allowing it to accept a ref for better integration with parent components. The component's structure is enhanced for improved accessibility, while maintaining its existing functionality for liking items. Additionally, the displayName property is set for better debugging and readability in React DevTools. _(2025-01-08)_

- Refactor UserCollection component to improve UI and accessibility

This commit introduces several enhancements to the UserCollection component, including the addition of a new icon for better visual representation and a refined layout for displaying collection details. The button's color logic has been simplified, and the tooltip has been replaced with a more accessible structure that includes the collection name and item count. These changes aim to enhance user experience and maintainability of the component. _(2025-01-06)_

- Enhance RootLayout metadata with theme color settings for improved user experience across light and dark modes. This update optimizes the application for user preferences and enhances overall accessibility. _(2024-12-26)_

- Refactor GenerativeModal component to enhance layout responsiveness and user interaction. Introduced AnimatePresence for smoother transitions between history and content views, improved button visibility with conditional rendering, and optimized class names for better adaptability across screen sizes. This update ensures a more intuitive user experience and maintains accessibility across various devices. _(2024-12-25)_

- Update AIControls component to improve button visibility on larger screens. Added a span element to conditionally display the button label only on extra-large screens, enhancing the user interface and ensuring better accessibility across different screen sizes. _(2024-12-25)_

- Refactor AiButton component to replace model selection with Listbox for improved user interaction. Enhanced styling and accessibility features in the model selection UI, ensuring a more streamlined experience when choosing AI models. _(2024-12-16)_


### ⚡ Optimizations

- Optimize sitemap generation with improved logging and configuration _(2025-03-10)_


### ✨ Enhancements

- Enhance country display in collections with interactive flag cards _(2025-03-05)_

- Enhance institution and country display with multi-value support and flag rendering _(2025-03-01)_

- Enhance item retrieval with fallback citation fetch _(2025-02-24)_

- Enhance findRelevantContent to support optional itemKey and generate URLs _(2025-02-18)_

- Enhance filter chips and add author/institution filter handling in ResourcesView _(2025-02-14)_

- Enhanced Select dropdowns accessibility by providing text for the label _(2025-01-29)_

- Enhanced LanguageSwitcher accessibility _(2025-01-29)_

- Enhance Item type definition to include collectionsAncestry and year properties _(2025-01-19)_

- Enhance caching mechanism in API by introducing collections management

- Added new caching structure for collections, allowing for efficient retrieval and storage of collection data.
- Implemented getCachedCollections function to fetch collections from the database if not present in the cache or if cache is ignored.
- Refactored cachedStatus to utilize a Map for improved data handling and retrieval.
- Updated getCachedStatus function to align with the new caching strategy, enhancing performance and reliability. _(2025-01-17)_

- Enhance metadata generation with cached status for improved company name handling

- Integrated getCachedStatus function to retrieve company name dynamically, enhancing metadata generation.
- Updated siteName in metadata to reflect the company name from cached status, ensuring accurate representation in generated content. _(2025-01-16)_

- Enhance metadata generation in item pages by adding support for Open Graph and alternate links. Introduced structured metadata including canonical URLs, language-specific links, media types, and Open Graph properties to improve SEO and social sharing capabilities. This update enriches the metadata returned for item pages, ensuring better visibility and engagement. _(2025-01-16)_

- Enhance item and status schemas by adding PDF cover page dimensions and refining link object type. Introduced 'PDFCoverPageWidth' and 'PDFCoverPageHeight' fields in the item table, and updated the status table to use an array of 'LinkObject' for links, improving data structure and consistency. _(2025-01-16)_

- Enhance DownloadModal with loading state and spinner. Updated ListModalBody to support loading indication during item download actions. Improved user experience by preventing interaction with the list while loading. Refactored ItemControls to integrate new loading state management. _(2025-01-15)_

- Enhance internationalization across multiple language files by updating translations for UI elements, improving pluralization handling, and adding new keys for better localization support. This includes adjustments in Arabic, Chinese, German, French, and Hindi translations, ensuring a consistent user experience across different languages. Additionally, the English language file has been removed as part of the localization strategy. _(2025-01-13)_

- Enhance caching logic in POST request to manage user likes

This commit updates the caching logic in the POST request handler for user likes. It now checks for existing likes and removes any soft-deleted entries before adding the new like. This change improves data integrity by ensuring that the cached likes accurately reflect the current state of user interactions, enhancing the overall user experience. _(2025-01-06)_

- Enhance caching logic in API to filter out soft-deleted user collections

This commit updates the caching logic in the getCachedUserCollectionKeys function to include a filter that excludes soft-deleted items. By using the 'and' operator in the query, it ensures that only active user collections are retrieved based on the collection ID. This change improves data integrity and aligns with the existing soft delete functionality, contributing to a more accurate representation of user collections in the application. _(2025-01-06)_

- Enhance user relations in schema by adding following, followers, and collections associations _(2025-01-02)_

- Enhance actions.ts with server-side functionality and database imports

- Added server-side functionality with "use server" directive.
- Imported database modules for user and likes management, setting the stage for future interactions with user data. _(2024-12-31)_

- Enhance database schema by incorporating user-related tables and relations

- Added userTable and userToLikesTable to manage user data and likes.
- Integrated userRelations and userToLikesRelations to establish connections between users and their liked items.
- Updated schema export to include new user-related structures. _(2024-12-27)_

- Enhance sitemap document retrieval by specifying fields. The getItems function in sitemap.ts now includes a fields parameter to limit the retrieved document properties to "key" and "updatedAt", optimizing data handling for sitemap generation. _(2024-12-23)_

- Enhance localization support by adding new languages and updating routing configuration

- Expanded supported locales in the routing configuration to include Hindi, French, and Chinese.
- Updated middleware matcher to accommodate the new languages.
- Added localization JSON files for Hindi, French, and Chinese, providing translations for UI elements and content.
- Ensured consistent locale handling across the application for improved user experience. _(2024-12-12)_


### ✨ Improvements

- Improve country filter chip display with ISO code and flag styling _(2025-03-05)_

- Improve cache key generation in searchIndex function _(2025-03-03)_

- Improve institution picker sorting and display in CollectionsList _(2025-03-03)_

- Improve ItemRow text wrapping and overflow handling _(2025-02-27)_

- Improve ChatModal screening and AI response handling _(2025-02-26)_

- Improve citation rendering with loading states and dynamic formatting _(2025-02-24)_

- Improve ChatModal with dynamic questions, reset functionality, and animated interactions _(2025-02-07)_

- Improve Footer accessibility by replacing span with semantic h3 tag _(2025-02-04)_

- Improve error modal accessibility with ARIA attributes _(2025-01-30)_

- Improve ResourcesView accessibility and event handling _(2025-01-29)_

- Improve year range filtering with null and NaN handling _(2025-01-29)_

- Improve error handling and display in authentication flow

- Updated Navbar to handle multiple authentication errors
- Added whitespace-pre-wrap to error message display for better formatting
- Refactored error message parsing to support multiple error messages _(2025-01-28)_

### ◀️ Revert

- Reverted the proofreading step due to vercel timing out functions that last for more than 15 seconds. _(2024-12-15)_

### ➕ Additions

- Add help content and localization for help modal in multiple languages _(2025-03-10)_

- Add retry mechanism for sitemap document fetching _(2025-03-10)_

- Add script to generate sitemap index file _(2025-03-10)_

- Add function to get total non-deleted items _(2025-03-10)_

- Add sitemap generation and update dependencies _(2025-03-10)_

- Add middleware support for item attachment downloads _(2025-03-09)_

- Add utility function to convert image URLs _(2025-03-09)_

- Add optional sitemap generation based on environment variable _(2025-03-05)_

- Add disabled state and styling for country link in country list _(2025-03-05)_

- Add comprehensive COUNTRIES constant with ISO country codes and full names _(2025-03-05)_

- Add country filter to Meilisearch search index query _(2025-03-05)_

- Add country search parameter to searchParamsLoader _(2025-03-05)_

- Add country filter to collections and resources with flag display _(2025-03-05)_

- Add 'More Filters' and 'Country' translations across localization files _(2025-03-05)_

- Add Article Processing Charge (APC) translations to localization files _(2025-03-05)_

- Add Programa Potenciar collection items configuration _(2025-03-04)_

- Add 'Knowledge Base' translation across all language files _(2025-03-04)_

- Add feature flag for institution filter in CollectionsList _(2025-03-03)_

- Added document filters _(2025-03-03)_

- Add useInstitutionsList hook for managing institution facets _(2025-03-01)_

- Add institution facet to search index configuration _(2025-03-01)_

- Add OpenAlex collection configuration to config.json _(2025-02-27)_

- Add OpenAlex logo files for light and dark modes _(2025-02-27)_

- Add datePublished to valueFormatter exclusion list _(2025-02-27)_

- Add horizontal padding to Navbar links list _(2025-02-27)_

- Add SDG4 Evidence Library translation across language files _(2025-02-27)_

- Add Sonner toast notifications to the application _(2025-02-26)_

- Add formatRange utility function for year-based filtering _(2025-02-24)_

- Add scroll option to search parameter loaders for better UX _(2025-02-19)_

- Add searchParams utility for managing query state with nuqs _(2025-02-17)_

- Add nuqs library for advanced query state management _(2025-02-17)_

- Add filter handling methods to useItemsList hook _(2025-02-14)_

- Add institution and author query parameters to items list filtering _(2025-02-14)_

- Add useItemsList hook for centralized items list management _(2025-02-13)_

- Add 'editAction' translation to all language files _(2025-02-12)_

- Add 'deleteAction' translation to all language files _(2025-02-12)_

- Add 'createdLabel' translation to all language files _(2025-02-12)_

- Add collection management dropdown with delete functionality in Profile page _(2025-02-12)_

- Add 'deleted' column to userCollection table and filter out deleted collections _(2025-02-12)_

- Add fetcherDELETE utility function for API requests _(2025-02-12)_

- Add DELETE route for user collections with authorization checks _(2025-02-12)_

- Add 'noCollections' translation to all language files _(2025-02-12)_

- Add fetcherPOST utility function for POST API requests _(2025-02-07)_

- Add server-only package for server-side code isolation _(2025-02-05)_

- Add default profile icon and update profile image handling _(2025-02-04)_

- Add fallback randomUUID function for crypto.randomUUID() _(2025-01-31)_

- Added extraFilters to the library filters _(2025-01-30)_

- Add 'Go to filters' translation across language files _(2025-01-29)_

- Added labels for list/grid icons _(2025-01-29)_

- Added label for Help icon _(2025-01-29)_

- Added Navbar icons aria labels, updated some spacing _(2025-01-29)_

- Add institution logos for eKitabu, UN, and UNICEF _(2025-01-22)_

- Add Atom feed generation for profile item listings _(2025-01-22)_

- Add XML escaping and unescaping utility functions in utils.ts _(2025-01-22)_

- Add root path redirect in middleware for improved navigation _(2025-01-20)_

- Added feed rewrite to middleware _(2025-01-19)_

- Add Atom feed generation in route.ts for item listings _(2025-01-19)_

- Add rate limited messages to multiple language files

- Introduced a new "rateLimitedMessage" key in various language JSON files to inform users when they have exceeded the rate limit for API requests.
- Updated translations for Arabic, Chinese, German, British English, American English, French, Hindi, Portuguese, and Swahili to include this new message, enhancing user experience and clarity during rate limit exceedance. _(2025-01-17)_

- Add caching for user status in API

- Introduced a new cachedStatus object to store user status data.
- Implemented getCachedStatus function to retrieve and cache status information, improving performance by reducing database queries.
- Added updateCachedStatus function to refresh the cached status when needed.
- Enhanced the caching mechanism for user-related data, ensuring efficient data retrieval and management. _(2025-01-16)_

- Add new API route for exporting items in specified formats _(2025-01-16)_

- Add RIS and BibTeX descriptions to download options in Portuguese and Swahili translations _(2025-01-15)_

- Add status table to database schema _(2025-01-15)_

- Add status table schema to database _(2025-01-15)_

- Added SW translation _(2025-01-15)_

- Added PT translation _(2025-01-15)_

- Added dropdown to collections _(2025-01-14)_

- Add shortLocalesNames for improved localization support _(2025-01-14)_

- Add collectionsAncestry property to Collection type for improved hierarchy management _(2025-01-14)_

- Add convertItem function for item format conversion to RIS and BibTeX _(2025-01-10)_

- Add TypeScript definitions for @citation-js modules _(2025-01-10)_

- Add new localization keys for liked items and collections in en.json _(2025-01-08)_

- Add citation field to item schema _(2025-01-07)_

- Add 'deleted' column to userToLikes schema for soft delete functionality _(2025-01-06)_

- Add GET API route for retrieving user items based on collection or likes _(2025-01-03)_

- Add user collection visibility options and constants for pagination _(2025-01-03)_

- Add user collection visibility options constant _(2025-01-02)_

- Add API route for creating user collections with validation and error handling _(2025-01-02)_

- Add itemToUserCollectionRelations to define relationships between items and user collections _(2025-01-02)_

- Add userCollectionRelations to define relationships between userCollection, items, and users _(2025-01-02)_

- Add userToFollowRelations for managing user follow relationships _(2025-01-02)_

- Add description field to user table schema _(2025-01-02)_

- Add itemToUserCollection table schema for managing item-user relationships _(2025-01-02)_

- Add userCollection table schema for managing user data _(2025-01-02)_

- Add userToFollow table schema for managing user follow relationships _(2025-01-02)_

- Add functions to retrieve profile information _(2024-12-31)_

- Add password field to user schema _(2024-12-30)_

- Add authentication function in actions.ts for user sign-in _(2024-12-30)_

- Add NextAuth configuration with Google provider and user likes tracking

- Introduced a new configuration file for NextAuth in `config.ts`.
- Integrated Google authentication using `next-auth/providers/google`.
- Implemented session callbacks to include user likes in the session object.
- Utilized DrizzleAdapter for database interactions with user likes data. _(2024-12-27)_

- Add drizzle configuration for PostgreSQL database connection _(2024-12-27)_

- Add user relations and likes tracking to database schema

- Introduced userToLikes table to manage relationships between users and their liked items.
- Updated itemRelations to include likes relation.
- Created userRelations to define user likes relationships.
- Established userToLikesRelations to link users with items they like. _(2024-12-27)_

- Add userToLikes table to database schema for tracking user likes on items _(2024-12-27)_

- Add user, account, session, and verification token tables to database schema for NextAuth integration _(2024-12-27)_

- Add setter function to utils for API POST requests _(2024-12-27)_

- Add NextAuth authentication with Google provider _(2024-12-26)_

- Add LinkObject type definition for link management in links.ts _(2024-12-20)_

- Add Locale type definition for internationalization support in i18n.ts _(2024-12-20)_

- Added localization for new link and attachment functionalities across multiple languages, including Arabic, Chinese, German, English, French, and Hindi. Updated resource messages to enhance user experience with copy link, copied confirmation, view, and download attachment options. _(2024-12-12)_

- Add caching mechanism for item retrieval in API _(2024-12-12)_

- Added originalFacet to the Collection type _(2024-12-12)_

- Added itemsEdtech index collections in the config _(2024-12-11)_

- Added null check for configCollections in the collections endpoint _(2024-12-11)_

- Added baseURL to the config json _(2024-12-09)_

- Add range filtering functionality in item search API _(2024-12-06)_

- Added attachment field label _(2024-12-05)_

- Added supabase url pattern to nextConfig _(2024-12-05)_

- Added server side rendering for item page _(2024-12-03)_

- Added <Analytics /> _(2024-12-03)_

- Added <Analytics /> _(2024-12-03)_

- Added docker and removed slowing _(2024-12-02)_

- Added ancestry to the Collection type _(2024-11-29)_

- Added CreatorType labels _(2024-11-28)_

- Added itemType labels _(2024-11-28)_

- Added displayColumns and columnLabels _(2024-11-28)_

- Added search scope and sort attribute to items route _(2024-11-27)_

- Added viewbox to icons to enable resizing _(2024-11-26)_

- Added search state handling for the items request _(2024-11-25)_

- Added meilisearch client to the items endpoint _(2024-11-25)_

- Added collections filtering based on the toml configuration file _(2024-11-22)_

- Added collections field back to the item table _(2024-11-22)_

- Added collections filtering in the items endpoint _(2024-11-22)_

- Added sorting to the endpoint and the frontend _(2024-11-20)_

- Added drizzle configuration to the project and installed relevant data fetching packages _(2024-11-20)_


### ➖ Removals

- Remove useHierarchy hook and inline its logic in useItemsList _(2025-02-17)_

- Remove console logs from LoadingComponent _(2025-02-13)_

- Removed description from user collections listbox _(2025-02-13)_

- Remove unused useSWRMutation hook in ProfileCollectionsList _(2025-02-13)_

- Remove AdapterAccount type import in user schema _(2025-02-03)_

- Removed unnecessary Suspense _(2025-01-22)_

- Removed dynamic chunked sitemap generation as they dont work on Next.js 15 as of now _(2025-01-19)_

- Remove collectionsAncestry property from Collection type definition in types.ts for cleaner data structure. _(2025-01-19)_

- Remove debug logging from searchIndex function in actions.ts to clean up code and improve performance. _(2025-01-15)_

- Remove unused LinkObject type definition from links.ts to streamline codebase and eliminate redundancy. _(2025-01-15)_

- Removed the display of collectionsAncestry in the item page _(2025-01-14)_

- Removed scroll: false on collection change _(2025-01-14)_

- Removed unneeded labels now that next-intl provides them _(2024-12-11)_

- Removed the colon from the row name _(2024-12-09)_

- Removed sticky from the pagination element _(2024-12-03)_

- Removed json files saving _(2024-12-02)_

- Removed json file saving _(2024-12-02)_

- Removed unnecessary left margin _(2024-11-21)_


### 🎨 UI Components

- Adjust filter section spacing in CollectionsList component _(2025-03-05)_

- Enhance collections filter UI with country picker and accordion layout _(2025-03-05)_

- Refactor extra values rendering with new ObjectView component _(2025-03-05)_

- Add Jacob Foundation accent color to Tailwind config _(2025-03-05)_

- Add Jacobs Foundation logos for light and dark themes _(2025-03-05)_

- Add localization for UI components and smart screening modal _(2025-03-04)_

- Add Programa Potenciar logos for light and dark themes _(2025-03-04)_

- Improve ResourceAuthors to handle multi-institution display with logo selection _(2025-03-01)_

- Add institution picker to CollectionsList and update related components _(2025-03-01)_

- Update OpenAlex accent color in Tailwind configuration _(2025-02-27)_

- Add OpenAlex accent color to Tailwind configuration _(2025-02-27)_

- Conditionally render Smart Screening button based on available fields _(2025-02-27)_

- Add label styling to Select component for consistent dark mode appearance _(2025-02-27)_

- Refactor Smart Screening Modal UI with improved form handling and layout _(2025-02-27)_

- Adjust Navbar links list padding for mobile and desktop views _(2025-02-27)_

- Add contact link to Footer button using external link from status _(2025-02-27)_

- Checking for ai-search flag for the AIChat component _(2025-02-26)_

- Refactor AIMarkdown component rendering and link handling _(2025-02-26)_

- Create custom Toast component with Sonner integration _(2025-02-26)_

- Improve Item page display with sorted metadata and visual divider _(2025-02-24)_

- Fix ResourceWrapper component rendering in AIMarkdown _(2025-02-24)_

- Add resource rendering support in AIMarkdown component _(2025-02-24)_

- Improve ChatModal UI with enhanced button and form styling _(2025-02-24)_

- Implement dynamic item data fetching with SWR and enhance Resource component flexibility _(2025-02-24)_

- Fix AI chat input responsiveness with max-width constraint _(2025-02-19)_

- Refine AI chat system prompt with stricter resource citation guidelines _(2025-02-19)_

- Enhance AIMarkdown component with improved link handling and Next.js Link support _(2025-02-19)_

- Refactor AiButton to use useSelectedModel hook for model selection _(2025-02-18)_

- Add AI chat input and model selection to Evidence Library _(2025-02-18)_

- Add external input support to ChatModal component _(2025-02-18)_

- Fixed sort button not being visible on profile mobile version _(2025-02-18)_

- Add useSelectedModel hook for managing AI model selection _(2025-02-18)_

- Add LinkWithParams component for query state-aware links _(2025-02-17)_

- Integrate NuqsAdapter in Providers component for query state management _(2025-02-17)_

- Update CollectionsList section background color for better visual contrast _(2025-02-14)_

- Refactor ResourcesView and related components to use ItemsContext _(2025-02-14)_

- Refactor ItemsList and useItemsList to separate components and hooks _(2025-02-13)_

- Add ItemsList component with dynamic rendering and internationalization support _(2025-02-13)_

- Refactor EvidenceLibrary to use useItemsList hook and simplify component structure _(2025-02-13)_

- Refactor async props handling in layout and page components _(2025-02-13)_

- Remove console logs in Profile page collection selection _(2025-02-12)_

- Adjust CollectionsList grid layout in AddButton component _(2025-02-12)_

- Update CollectionsList to handle empty collections and improve layout _(2025-02-12)_

- Refactor Navbar component with responsive design and mobile-friendly adjustments _(2025-02-07)_

- Enhance AI button with localized question generation and PostHog tracking _(2025-02-07)_

- Add className prop support to AIHeader component with tailwind-merge _(2025-02-06)_

- Fix AI model selection index boundary check _(2025-02-05)_

- Fix AI model selection validation in Item component _(2025-02-04)_

- Fixed navigation buttons overlaying over the item text _(2025-02-04)_

- Enhance CollectionsList with responsive styling and sticky year filter _(2025-01-31)_

- Refactor ChatModal styling and input import _(2025-01-31)_

- Improve FullScreenModal responsive styling and backdrop _(2025-01-31)_

- Optimize scrollHeight handling in CollectionCategory component _(2025-01-31)_

- Replace FullScreenModal with DialogModal in Resource and EvidenceLibrary components _(2025-01-31)_

- Adjust input and textarea text sizes for responsive design _(2025-01-30)_

- Disable user scaling in layout and library metadata _(2025-01-30)_

- Changed search section layout style to account for the new extraFilters _(2025-01-30)_

- Changed Spinner to absolute positioning to prevent layout shift _(2025-01-30)_

- Updated ThemeSwitcher style _(2025-01-30)_

- Changed Login button style on mobile and wide style _(2025-01-30)_

- Set input icons are aria hidden _(2025-01-30)_

- Enhance Textarea secondary color variant with focus outline _(2025-01-30)_

- Add extraFilters prop to ResourcesView component _(2025-01-30)_

- Add reusable DialogModal and FullScreenModal components, replacing AIModal _(2025-01-30)_

- Improve Footer quick links semantic structure with list elements _(2025-01-29)_

- Remove redundant id attribute from PageContainer components _(2025-01-29)_

- Add focus outline styling to tertiary Select variant _(2025-01-29)_

- Enhance secondary input variant with focus outline styling _(2025-01-29)_

- Improve Navbar button styling and hydration warning _(2025-01-29)_

- Add session status to LoadingScreen component _(2025-01-29)_

- Temporarily disable social media links in Footer

- Commented out the "Stay Connected" section in the Footer component
- Used conditional rendering with `false` to hide social media links
- Preserves the existing component structure for potential future re-enabling _(2025-01-29)_

- Update "Coming Soon" tag styling in Resource component

- Modified the styling of the "Coming Soon" tag to use a more subtle, accent-based design
- Changed background and text colors to improve visual integration
- Maintained the existing responsive width behavior _(2025-01-29)_

- Improve collection hierarchy checkbox label styling

- Added custom label classNames to CollectionHierarchy checkbox
- Applied text opacity styling for better visual hierarchy in light and dark modes _(2025-01-29)_

- Added aria labels to DropDownIcon component _(2025-01-29)_

- Refactor Navbar theme and language switcher components

- Removed Skeleton wrapper from ThemeSwitcher component
- Added disableRipple prop to theme toggle Button
- Improved LanguageSwitcher with tabIndex and minor layout adjustments
- Simplified error handling in LoginModal error parsing _(2025-01-28)_

- Improve collection navigation with semantic HTML list elements

- Replaced div elements with semantic li and ul tags in CollectionLevel component
- Enhanced accessibility by using more meaningful HTML structure
- Maintains existing nested collection rendering logic _(2025-01-28)_

- Add collection management features to Resource and ItemControls components

- Introduced AddButton export and enhanced its functionality
- Added support for revalidating results and tracking current collection
- Updated ItemControls to include new 'add' interaction type
- Propagated collectionId through ResourcesView and ResourcesList components _(2025-01-28)_

- Add print-specific hidden classes to UI components

- Added print:hidden class to Navbar, Footer, ItemControls, and Item page components
- Ensures UI elements are hidden when printing the page
- Improves print view by removing unnecessary interactive elements _(2025-01-28)_

- Add print and screen media query screens to Tailwind config

- Introduced custom screen variants for print and screen media queries
- Expanded Tailwind configuration to support media-specific styling
- Enables more flexible responsive and print-specific design options _(2025-01-28)_

- Conditionally render delete button in ResourcesView FilterChips

- Added conditional rendering for delete button based on collections length
- Wrapped delete button in a motion.div with AnimatePresence
- Improved UI logic to only show delete button when collections exist _(2025-01-27)_

- Enhance ResourceData component with dynamic element rendering and datetime support

- Added support for specifying custom HTML element type (time or span)
- Introduced datetime attribute for semantic time representation
- Used React.createElement for flexible element rendering
- Maintained existing styling and functionality _(2025-01-27)_

- Improve semantic HTML and structure in CollectionsList component

- Replaced div elements with semantic HTML tags (aside, section)
- Enhanced accessibility by using more meaningful HTML elements
- Maintained existing styling and functionality
- Improved component structure for better readability _(2025-01-27)_

- Internationalize CreateCollectionModal with translation support

- Added useTranslations hook to dynamically render text in CreateCollectionModal
- Replaced hardcoded strings with translation keys for collection name, description, and visibility
- Updated placeholder texts and button labels to use translations
- Mapped collection visibility options to translated names _(2025-01-27)_

- Apply PageContainer to EvidenceLibrary, Item, and Profile pages

- Replaced direct main/div layout with new PageContainer component
- Maintained existing layout properties like flex and gap configurations
- Ensures consistent page layout and responsive design across multiple pages _(2025-01-27)_

- Add PageContainer component for consistent page layout

- Created a new PageContainer component to provide a standardized, responsive layout for main page content
- Implemented max-width and responsive padding to ensure consistent page structure across the application

This change aims to improve the overall layout consistency and responsiveness of the application. _(2025-01-27)_

- Enhance link components with consistent underline styling

- Updated DOIWrapper, URLWrapper, and valueFormatter components to apply 'underline="always"' for links, ensuring a consistent visual cue across the application.
- Modified the CollectionLevel component to change the underline style from 'hover' to 'always', improving accessibility and user experience.

These changes aim to provide a more uniform appearance for links, enhancing usability and clarity for users. _(2025-01-23)_

- Enhance internationalization support for authentication messages

- Added new translation keys for authentication-related error messages in multiple languages (Arabic, Chinese, German, English, French, Hindi, Portuguese, and Swahili).
- Updated the LoginModal component to utilize the new translation keys for improved error handling during user login and registration processes.

These changes aim to provide a more inclusive user experience by ensuring clear and localized feedback for authentication errors. _(2025-01-23)_

- Implement internationalization for login modal and navbar

- Updated the LoginModal component to utilize translations for login, register, and other UI elements, enhancing accessibility for non-English users.
- Integrated translation support in the Navbar component to ensure consistent language usage across the application.
- Added new translation keys for login, register, continue with Google, and 'or' in multiple language files (Arabic, Chinese, German, English, French, Hindi, Portuguese, and Swahili).

These changes aim to improve user experience by providing localized content, making the application more user-friendly for a diverse audience. _(2025-01-23)_

- Enhance LoginModal with loading state management

- Introduced a loading state to the LoginModal to provide feedback during authentication.
- Updated the handleSubmit function to set loading state while processing login or registration.
- Disabled the submit buttons during loading to prevent multiple submissions.

These changes aim to improve user experience by clearly indicating when the login process is in progress. _(2025-01-23)_

- Enhance ItemControls component with feature flag for print button

- Integrated a feature flag to conditionally enable or disable the print button based on the user's settings.
- Improved the user experience by ensuring the print button is only visible when printing is enabled.

These changes aim to provide a more tailored interaction for users by managing feature visibility effectively. _(2025-01-22)_

- Refactor Footer component for improved readability and structure

- Cleaned up the Footer component by standardizing indentation and formatting for better code clarity.
- Enhanced the rendering logic for footer links and social media connections, ensuring consistent layout and styling.
- Added conditional rendering for privacy policy and terms of service links based on availability in the footer data.

These changes aim to improve the maintainability of the Footer component and enhance the overall user experience by ensuring a clear and organized footer layout. _(2025-01-22)_

- Add DeepSeek icon component _(2025-01-22)_

- Enhance LikeButton and Resource components with revalidation logic

- Added revalidation support in LikeButton to ensure updated likes after mutation.
- Updated Resource component to pass revalidation function to LikeButton.
- Introduced isItemsFetching state in various components to manage loading states effectively.
- Improved data fetching logic in EvidenceLibrary and Item components to handle loading states and revalidation.

These changes aim to improve user experience by ensuring accurate and timely updates of likes and resource interactions. _(2025-01-22)_

- Changed DOI/Link colors to use the custom env ones _(2025-01-22)_

- Refactor profile page metadata handling and improve data fetching

- Introduced a new `generateMetadata` function to enhance metadata generation for the profile page, utilizing the `libraryMetadata` function for better clarity and structure.
- Updated the parameters to include `locale` in the profile page's metadata generation.
- Maintained existing functionality for fetching profile data and liked posts, ensuring seamless integration with the updated metadata logic.

These changes aim to improve the organization and clarity of metadata handling within the profile page component. _(2025-01-22)_

- Refactor metadata generation in library page

- Renamed `generateMetadata` to `libraryMetadata` for clarity and updated its parameters to include `pathname`.
- Introduced a new `generateMetadata` function that calls `libraryMetadata` with a default pathname of "/lib".
- Enhanced the URL building logic to use the provided pathname instead of a hardcoded value.

These changes aim to improve the structure and clarity of metadata generation for the library page. _(2025-01-22)_

- Add Mistral AI model integration and SVG icon component

- Introduced a new SVG icon component for Mistral in `src/components/icons/Mistral.tsx`.
- Updated the AI models in `src/constants/ai.ts` to include Mistral, enhancing the AI capabilities of the application.
- Modified the AI provider list in `src/lib/ai.ts` to incorporate the Mistral SDK, ensuring it is available for use.

These changes aim to expand the AI model offerings within the application, providing users with more options for AI interactions. _(2025-01-22)_

- Refactor Tailwind configuration for enhanced color management

- Updated the accent color configuration to use environment variables for better flexibility.
- Introduced new color variables for links, collections, and DOIs, allowing for dynamic styling based on environment settings.
- Enhanced the `generateColorVariants` function to support light and dark color variants, improving color handling throughout the application.
- Updated color generation logic to ensure fallback options are in place, enhancing robustness.

These changes aim to improve the styling capabilities of the application by allowing for more dynamic and configurable color management. _(2025-01-22)_

- Refactor ItemControls and Resource components for improved interaction and code clarity

- Changed `onPress` to `onPressStart` in ItemControls for better event handling.
- Cleaned up code formatting and structure in Resource component, enhancing readability.
- Updated link handling in Resource to prevent default behavior under specific conditions, improving navigation experience.
- Enhanced the layout of ResourceInteractions for better visual consistency.

These changes aim to streamline user interactions and improve code maintainability across the components. _(2025-01-22)_

- Remove unnecessary delay in ServerComponent for improved performance

- Eliminated the 10-second delay in the ServerComponent, streamlining the data retrieval process.
- This change enhances the responsiveness of the application by reducing wait times during item data fetching.

These changes aim to optimize the performance of the ServerComponent, contributing to a better user experience. _(2025-01-21)_

- Testing streamingMetadata

- Added `streamingMetadata` option in `next.config.mjs` for improved data handling.
- Upgraded Next.js version to `15.2.0-canary.18` in both `package.json` and `package-lock.json` for access to the latest features and fixes.
- Introduced a new `LoadingComponent` to manage loading states more effectively, replacing the previous layout component.
- Refactored `ItemPage` to utilize `Suspense` for better loading management, enhancing user experience during data fetching.
- Created a new `ServerComponent` to handle item data retrieval asynchronously, improving performance.

These changes aim to optimize the loading experience and leverage the latest Next.js capabilities for better application performance. _(2025-01-21)_

- Update Footer component layout for improved alignment

- Adjusted the alignment of items in the Footer component by modifying the flex properties to ensure consistent vertical alignment across different screen sizes.
- Enhanced the overall structure of the Footer for better responsiveness and visual appeal.

These changes aim to improve the user experience by providing a more organized and visually appealing footer layout. _(2025-01-20)_

- Refactor Item component to enhance regex parsing and link rendering

- Introduced a new `createRegexParser` function to handle regex matching and rendering of DOIs and URLs within the Item component.
- Added `DOIWrapper` and `URLWrapper` components for improved link handling and display.
- Updated the `Extra` component to utilize the new regex parser, enhancing the way DOIs and URLs are presented.
- Improved overall structure and readability of the code, ensuring better maintainability and performance.

These changes aim to enhance the user experience by providing clearer and more interactive links within the Item component. _(2025-01-20)_

- Update Item component layout for improved responsiveness

- Adjusted the layout of the related items section in the Item component by adding a gap between flex items.
- Enhanced the visual structure to better accommodate different screen sizes, ensuring a more user-friendly experience.

These changes aim to improve the overall layout and responsiveness of the Item component. _(2025-01-20)_

- Enhance ItemControls component with loading state and animation

- Added loading prop to ItemControls to manage loading state.
- Integrated framer-motion for animated loading spinner display.
- Updated Item component to pass loading state to ItemControls, improving user experience during data fetching.

These changes aim to enhance the responsiveness and visual feedback of the application while handling item interactions. _(2025-01-20)_

- Add layout and loading components with suspense for improved data handling _(2025-01-20)_

- Enhance EvidenceLibrary and Item components with last fetched data management

- Integrated `useLastFetchedData` hook in both `EvidenceLibrary` and `Item` components to manage and persist last fetched data.
- Updated `Item` component to handle loading state with a spinner and improved data handling for AI features.
- Ensured that last fetched data is set upon successful API responses, optimizing data retrieval and user experience.

These changes aim to improve data management and enhance the responsiveness of the application. _(2025-01-20)_

- Refactor API routes and enhance caching logic

- Updated item retrieval checks in POST requests to ensure proper validation of cached items, preventing errors when items are not found.
- Improved handling of attachments by ensuring that `attachmentsData` is safely iterated, even when undefined.
- Refactored caching functions in the like route to utilize asynchronous retrieval methods for user likes, enhancing performance and reliability.
- Cleaned up imports in layout components to streamline dependencies and improve code clarity.

These changes aim to enhance the robustness of API responses and optimize caching mechanisms across the application. _(2025-01-20)_

- Enhance ItemRow component to support custom row names and improved value handling

- Added a new optional prop 'customRowName' to allow for dynamic row naming.
- Refactored row value determination logic to handle custom names and improve fallback behavior.
- Updated rendering logic to ensure proper display of row values based on the new conditions. _(2025-01-19)_

- Enhance ItemControls component with Zotero integration and preferences management

- Added new buttons for "Open in Zotero" and "View on Zotero" functionalities, allowing users to interact with Zotero directly from the item controls.
- Introduced a PreferencesModal and PreferenceSwitch components to manage user preferences, utilizing local storage for state persistence.
- Updated button configurations to include new interactions and improved filtering based on user preferences.
- Refactored existing button handling to accommodate the new features, enhancing overall user experience and functionality. _(2025-01-19)_

- Fix Resource component link handling to prevent navigation on missing item key

- Updated the href attribute to use an empty string as a fallback for itemData?.key.
- Added an onClick event handler to prevent default navigation if itemData?.key is not available, enhancing user experience and preventing errors. _(2025-01-19)_

- Fix text handling in Markdown component to preserve line breaks for QuoteHighlight class

- Updated the createRehypeWrapper function to replace escaped newline characters with actual newlines when the className is "QuoteHighlight", ensuring proper text formatting in rendered output. _(2025-01-19)_

- Enhance Button and Switch components with new styles

- Added 'invisible' variant to Button component for improved styling options.
- Updated label style in Switch component to adjust margin, enhancing layout consistency. _(2025-01-19)_

- Implement accordion state management in CollectionsList component

- Introduced accordionGlobalExpanded state in CacheProvider to manage the expansion state of collection items.
- Updated InnerCollectionList to utilize the new accordion state, allowing for dynamic selection and improved user experience.
- Refactored Accordion component to handle selection changes, enhancing interactivity and state synchronization across the application. _(2025-01-19)_

- Refactor Collections and DOI handling in items.tsx for improved structure and usability

- Introduced CollectionLevel component to render collections hierarchically, enhancing organization and readability.
- Updated CollectionsRow to utilize CollectionLevel for rendering collections, simplifying the component structure.
- Enhanced DOI linking within the Extra component, improving citation usability.
- Improved code formatting and consistency throughout the file. _(2025-01-19)_

- Enhance utility functions for improved parameter handling and query building

- Introduced defaultParams function to streamline the extraction of search parameters, providing a consistent structure for pagination, sorting, and filtering.
- Updated buildItemsQuery to utilize new parameter structure, ensuring better query generation for API requests.
- Improved handling of collections and search parameters with optional chaining and trimming for cleaner output.
- Enhanced code readability and maintainability by refactoring existing logic and ensuring consistent formatting. _(2025-01-19)_

- Update package dependencies to include xmlbuilder2 and related modules

- Added xmlbuilder2 version 3.1.1 to package.json and package-lock.json for enhanced XML building capabilities.
- Introduced new dependencies: @oozcitak/dom, @oozcitak/infra, @oozcitak/url, and @oozcitak/util, ensuring compatibility and functionality with xmlbuilder2.
- Updated esprima and sprintf-js versions to maintain up-to-date dependencies and improve overall project stability. _(2025-01-19)_

- Implement hierarchical collection rendering and DOI linking in items.tsx

- Added CollectionRow component to render collections in a hierarchical structure, improving the organization of collection display.
- Introduced Extra component to extract and link DOIs within citation text, enhancing the usability of citation information.
- Refactored Collections component to utilize the new hierarchy structure for rendering collections, improving code clarity and maintainability. _(2025-01-17)_

- Refactor getExtraValues utility to improve key-value extraction from input string

- Replaced the previous implementation of getExtraValues with a more streamlined approach that splits input by new lines and extracts key-value pairs using a colon delimiter.
- Enhanced readability and maintainability of the code by simplifying the logic for handling keys and values, ensuring better performance in processing extra citation information. _(2025-01-17)_

- Enhance error handling in ChatModal component

- Updated the onError function to differentiate between general errors and rate limit exceedance, providing more specific feedback to users.
- Modified error message handling to append appropriate messages based on the error type, improving user experience during API interactions.
- Changed the condition for error message styling to use unique error IDs, ensuring better identification of error messages in the UI. _(2025-01-17)_

- Enhance navigation logic in ItemControls component

- Updated the onClick handler for the return button to check the browser history length before navigating back. If there is no history, it now redirects to the "/lib" page, improving user experience and navigation flow. _(2025-01-17)_

- Remove static metadata definition from layout component to streamline metadata handling. This change sets the stage for future enhancements in dynamic metadata generation. _(2025-01-17)_

- Refactor layout component to enhance metadata generation with cached status

- Removed static metadata definition and introduced generateMetadata function to dynamically fetch company name using getCachedStatus.
- Updated page title and description to reflect the company name, improving the relevance of generated content. _(2025-01-17)_

- Refactor Citation component and enhance extra value handling

- Introduced getExtraValues utility to improve string parsing and filtering of DOI values.
- Replaced the previous Extra component with inline logic for better readability and performance.
- Updated Collections component to conditionally render filtered extra values with DOI links and formatted dates.
- Improved overall structure and clarity of the valueFormatter function for enhanced data presentation. _(2025-01-17)_

- Refactor getExtraValues function to improve string parsing logic

- Renamed parameter in getExtraValues function for clarity and updated its implementation to split the input string based on "KerkoCite", enhancing data extraction capabilities. _(2025-01-17)_

- Refactor utility functions and add getExtraValues for enhanced data handling

- Improved code readability by restructuring fetcher and setter functions for better clarity.
- Expanded buildItemsQuery function to destructure parameters for easier access.
- Introduced getExtraValues function to parse and map key-value pairs from a string, enhancing data extraction capabilities. _(2025-01-17)_

- Refactor CopyButton component for improved URL handling based on locale

- Updated URL generation logic in the CopyButton component to conditionally set the pathname based on the current locale.
- Ensured that the default locale uses a simplified URL structure, enhancing usability and consistency in link sharing. _(2025-01-16)_

- Refactor Base component to utilize cached status for improved performance

- Replaced direct database query for user status with getCachedStatus function to enhance performance by reducing database load.
- Updated Providers component to accept the new status format, ensuring consistent data handling across the application. _(2025-01-16)_

- Enhance metadata generation to improve attachment handling

- Introduced a new variable to check for the existence of PDF cover page images in the metadata generation process.
- Updated the media object to use the new variable for retrieving image and PDF URLs, ensuring more reliable attachment data.
- Adjusted image dimensions to default values if specific attributes are not present, enhancing layout consistency. _(2025-01-16)_

- Refactor Footer and Providers components to utilize useStatus for dynamic content rendering

- Removed unused links import and integrated useStatus hook in Footer for dynamic logo and footer content based on company status.
- Updated logo source paths in both Footer and LoadingScreen components to reflect the current company name dynamically.
- Enhanced conditional rendering of footer information to ensure only relevant data is displayed, improving overall user experience. _(2025-01-16)_

- Refactor Resource component to enhance URL handling and improve link rendering

- Introduced a new FixURL function to ensure URLs are correctly formatted, enhancing the reliability of links.
- Updated ResourceInteractions to utilize the useStatus hook for dynamic URL management based on the current status.
- Improved conditional rendering of the NextUILink component to only display when a valid URL is present, contributing to better user experience. _(2025-01-16)_

- Update EvidenceLibrary icon dimensions for improved layout consistency

- Adjusted the SVG viewBox from '0 0 24 24' to '0 0 26 24' to enhance the visual alignment of the EvidenceLibrary component.
- This change contributes to the overall responsiveness and consistency of the layout across different screen sizes. _(2025-01-16)_

- Refactor layout components to unify styling and enhance responsiveness

- Updated Base and Navbar components to change style references from 'edtechhub' to 'wide' and 'small', improving layout consistency.
- Introduced useStatus hook in Navbar for dynamic logo and link management based on company status.
- Centralized icon management with NAVBAR_ICONS and adjusted link rendering logic for better maintainability. _(2025-01-16)_

- Refactor EvidenceLibrary component to improve layout consistency

- Adjusted padding in the EvidenceLibrary component to enhance visual alignment and responsiveness.
- Updated the Switch component's container to ensure consistent styling across different screen sizes. _(2025-01-16)_

- Update config.json to modify style and accent, and add new itemsEkitabu configuration

- Changed the style from 'edtechhub' to 'wide' and set the accent to 'opendeved'.
- Introduced a new 'itemsEkitabu' section with multiple enabled items, enhancing the configuration for item categorization. _(2025-01-16)_

- Refactor Item component to improve conditional rendering and data handling

- Updated the AI button and related items rendering logic to ensure they only display when the relevant data is available.
- Removed the unused formatItemToOriginalFormat function to streamline the code.
- Enhanced the SWR fetch condition to check for item existence, improving data integrity. _(2025-01-16)_

- Refactor NotFoundPage component to utilize BaseLayout and NotFound components for improved structure and user experience. Removed unnecessary redirection logic, enhancing code clarity and maintainability. _(2025-01-16)_

- Refactor valueFormatter in items.tsx to simplify finalValue processing and enhance class name handling for layout consistency. This change improves code readability and maintains visual integrity in the component's rendering. _(2025-01-16)_

- Now checking for accent environment variable, and added new accent color _(2025-01-16)_

- Refactor ChatModal component to replace paragraph element with a div for improved styling and layout consistency. Updated class names to maintain visual integrity in both light and dark modes. _(2025-01-16)_

- Refactor Download functionality in ItemControls component. Introduced DownloadModal for improved user experience when downloading items in RIS and BibTeX formats. Updated DownloadButton to utilize the new modal, enhancing code organization and readability. _(2025-01-15)_

- Refactor EvidenceLibrary and Profile components to streamline query parameter handling. Introduced queryParams object for cleaner code and improved readability. Updated API calls to use the new itemsQuery and itemsURL for better data fetching. Enhanced Profile component with updated labels for liked and saved items, improving localization support. _(2025-01-15)_

- Enhance ResourcesView component with download functionality and improved data handling. Integrated useFormatter for better number and date formatting, added queryParams and params to ContentActions for dynamic data handling, and implemented DownloadModal for item downloads. Updated print citations button to reflect total items accurately. _(2025-01-15)_

- Integrate status data into layout and providers. Fetch status from the database in Base component and pass it to Providers and CacheProvider for improved state management and context handling. _(2025-01-15)_

- Update styling for InstitutionLogo and Card components. Changed Card component to have rounded corners and adjusted InstitutionLogo background for improved visual consistency. This enhances the overall presentation of items in the valueFormatter. _(2025-01-14)_

- Refactor institution logo components to use tailwind-merge for className handling. Updated InstitutionLogo and OpenDevLogo components to merge additional class names, improving styling flexibility and maintainability. This change enhances the overall consistency and readability of the logo rendering code. _(2025-01-14)_

- Refactor valueFormatter to enhance rendering and formatting. Introduced a new finalValue transformation for improved display of extra values, ensuring better formatting. Updated Citation component to conditionally render the InstitutionLogo, enhancing visual consistency. This change improves code readability and maintains the overall presentation of items. _(2025-01-14)_

- Enhance Citation component and add institution logo rendering. Updated styling for the Citation component and introduced a new institution logo display feature using the Card component. This improves visual presentation and maintains consistency in logo rendering. _(2025-01-14)_

- Add accent variant to Card component for enhanced styling options _(2025-01-14)_

- Update AboutUs icon SVG: Adjusted viewBox dimensions from 24 to 22 for better alignment and rendering. This change improves the visual consistency of the icon across different usages. _(2025-01-14)_

- Refactor ResourceAuthors component to improve institution logo rendering. Updated variable naming for clarity and ensured conditional rendering of the institution logo component. This change enhances code readability and maintainability. _(2025-01-14)_

- Refactor institution logo components and improve logo rendering. Introduced reusable components for institution logos, enhancing code maintainability. Updated logo export structure for better prop handling and consistency across institution logos. _(2025-01-14)_

- Updated resource page spacing on mobile _(2025-01-13)_

- Refactor EvidenceLibrary component layout for improved responsiveness and internationalization support. Updated class names to enhance styling consistency across different screen sizes, ensuring a better user experience in various language orientations. _(2025-01-13)_

- Enhance internationalization in Navbar component by adjusting margin classes for icons to support both LTR and RTL layouts. This change improves localization and user experience, ensuring consistent styling across different language orientations. _(2025-01-13)_

- Enhance internationalization in CollectionsList component by integrating translation for the search placeholder. This improves localization and user experience by providing a translated prompt for searching collections, aligning with ongoing efforts to support multiple languages across the application. _(2025-01-13)_

- Update ResourcesView component to improve layout handling by adjusting the rendering logic based on the view type and data availability. This change enhances the user experience by ensuring a more responsive design when no resources are found, aligning with ongoing internationalization efforts across the application. _(2025-01-13)_

- Enhance internationalization in GenerativeModal component by integrating useFormatter for date formatting and updating labels to use translation functions. This improves localization and user experience by ensuring consistent language support across various UI elements. _(2025-01-13)_

- Enhance internationalization support in Resource component by integrating translation functionality. Updated modal header to use translated string for collection selection, improving localization and user experience. _(2025-01-13)_

- Update CollectionHierarchy component to support RTL layout by adjusting margin classes for better internationalization compatibility. _(2025-01-13)_

- Refactor internationalization handling by updating default locale to 'en-GB' and ensuring consistent locale usage across components. This commit modifies the RootPage, AI API routes, and routing configuration to utilize the new default locale, enhancing localization support throughout the application. _(2025-01-13)_

- Refactor Profile component to enhance UI and functionality _(2025-01-13)_

- Fixed DropDownIcon component props _(2025-01-13)_

- Refactor layout dimensions across multiple components for improved consistency

This commit updates various components to use consistent rem-based dimensions instead of pixel values, enhancing responsiveness and maintaining a cohesive design. Key changes include adjustments to the CollectionsList, GenerativeModal, ResourcesView, Base, Footer, Navbar, EvidenceLibrary, Item, and Profile components. Additionally, global styles are modified to set a base font size for better accessibility on smaller screens. _(2025-01-10)_

- Refactor ModelSelector to use ListModalBody for improved UI and functionality

This commit replaces the previous Listbox implementation in the ModelSelector component with the new ListModalBody component. The update enhances the user experience by streamlining the selection process for AI models, providing a clearer layout and better integration of model details. The description and action handling are also updated to align with the new component structure. _(2025-01-10)_

- Enhance ItemControls with DownloadButton component for item downloads

This commit introduces a new DownloadButton component within the ItemControls, allowing users to download items in RIS and BibTeX formats. The button triggers a modal that provides format options and handles the conversion and download process. Additionally, the button configuration is updated to integrate the new DownloadButton, improving the overall functionality and user experience of the item controls. _(2025-01-10)_

- Hid the Read Document button _(2025-01-10)_

- Update Citation component to allow text wrapping in the citation display. This change enhances readability by adding the 'break-all' class to the citation container, ensuring that long citation texts are properly formatted within the layout. _(2025-01-10)_

- Update English localization in en.json to include a new download description for resources, enhancing user guidance on available formats. _(2025-01-10)_

- Add ListModalBody component for enhanced modal functionality _(2025-01-10)_

- Refactor DropDownIcon in EvidenceLibrary component for improved readability and performance

This commit extracts the DropDownIcon function from the ContentInteractions component, enhancing code clarity and reusability. The new implementation simplifies the rendering of icons within dropdowns, contributing to a cleaner structure. Additionally, minor adjustments to the count label rendering logic are made for better consistency in displaying resource counts. These changes aim to improve the overall maintainability and user experience of the EvidenceLibrary component. _(2025-01-08)_

- Enhance EvidenceLibrary component with improved sorting and view management

This commit introduces new sorting and view management features in the EvidenceLibrary component. It adds a SortComponent and ScopeComponent for better item organization, utilizing dropdowns for sorting and filtering. The component now supports dynamic view switching between list and grid formats, enhancing user experience. Additionally, the header and count label props are made optional, allowing for greater customization. Various icon imports are updated to reflect these changes, improving the overall functionality and visual consistency of the component. _(2025-01-08)_

- Enhance Profile component with dynamic item count display and improved description handling

This commit introduces a new count label in the ItemsList component, utilizing localization and formatting for better user experience. It also adds two wrapper components, NumberWrapper and CollectionWrapper, for consistent styling of item counts and collection names. Additionally, the Profile component's description handling is updated to display a more user-friendly message when no description is provided, enhancing overall clarity and usability. _(2025-01-08)_

- Enhance Button component with new 'tertiary' variant for improved styling options

This commit adds a new 'tertiary' variant to the Button component, providing additional styling options for better visual differentiation. The new variant includes specific text and background colors for both light and dark themes, enhancing the overall customization capabilities of the Button component. _(2025-01-08)_

- Update UserCollection component to display dynamic collection description

This commit modifies the UserCollection component to replace the static placeholder text with a dynamic description sourced from the collection object. This change enhances the component's functionality by providing relevant information to users, improving the overall user experience. _(2025-01-08)_

- Enhance ResourcesView component with new props for header and view management

This commit updates the ResourcesView component to accept optional props for a header and a view type, allowing for greater customization of the component's layout. The ResourcesList function is modified to conditionally render its layout based on the view type, improving the flexibility of the component. Additionally, state management for the view type is introduced, enhancing user interaction and experience within the resources section. _(2025-01-08)_

- Enhance Resource component with responsive styling and CopyButton updates

This commit modifies the Resource component to improve its responsiveness by adding container classes and adjusting padding for different screen sizes. The CopyButton is updated to accept additional class names for better styling flexibility, enhancing its integration within the Resource component. These changes aim to improve the overall user experience and visual consistency across various devices. _(2025-01-08)_

- Enhance CopyButton component to support additional class names for styling

This commit updates the CopyButton component to accept an optional 'classNames' prop, allowing for more flexible styling of the button, icon, and text elements. The changes improve the component's customization capabilities while maintaining existing functionality for copying content. This enhancement aligns with previous improvements to the CopyButton, further refining its usability and integration within the application. _(2025-01-08)_

- Add Extra component for DOI linking in valueFormatter _(2025-01-08)_

- Refactor citation rendering in items.tsx to use Citation component

This commit introduces a new Citation component that encapsulates the rendering logic for citations, improving code clarity and reusability. The valueFormatter function is updated to utilize this new component, ensuring that citation values are displayed correctly while maintaining the functionality of the CopyButton for easy copying. This change enhances the overall structure of the code and simplifies future modifications related to citation rendering. _(2025-01-07)_

- Enhance CopyButton component to support content reference for clipboard copying

This commit updates the CopyButton component to accept an optional 'contentRef' prop, allowing it to copy text from a referenced DOM element if no content is provided. This change improves the flexibility of the CopyButton, enabling it to handle various content sources for copying, while maintaining existing functionality for direct content copying. _(2025-01-07)_

- Remove unused citation-js import and related citation fetching logic from Item component. This simplifies the component's code while maintaining its core functionality, ensuring a cleaner and more efficient implementation. _(2025-01-07)_

- Refactor citation-js import in Item component for TypeScript compatibility

This commit updates the import statement for the citation-js library in the Item component to ensure TypeScript compatibility by adding a comment to suppress type errors. This change enhances the integration of citation functionality while maintaining code quality. _(2025-01-06)_

- Add citation support in Item component and update translations

This commit introduces citation functionality in the Item component by integrating the citation-js library. A new function, formatItemToOriginalFormat, is added to format item data for citation. Additionally, the component now fetches citation data using SWR and displays it conditionally. The English translation file is updated to include a new entry for "citation," enhancing the user interface by providing users with access to citation information alongside item details. _(2025-01-06)_

- Refactor ItemRow component to support optional value prop

This commit updates the ItemRow component to accept an optional 'value' prop, allowing for more flexible data rendering. If 'value' is provided, it will be used instead of the original item value, enhancing the component's versatility in displaying item information. This change improves the overall functionality of the items feature by accommodating different data sources. _(2025-01-06)_

- Add citation formatting support in valueFormatter

This commit introduces a new citation formatting function within the valueFormatter, allowing for the rendering of bibliographic citations in APA format. The implementation includes a new UI component that displays the formatted citation alongside a CopyButton for easy copying. This enhancement improves the functionality of the items component by providing users with a convenient way to access and copy citation information. _(2025-01-06)_

- Enhance CopyButton component to support icon-only display

This commit adds a new 'isIconOnly' prop to the CopyButton component, allowing it to render without text when set to true. The button's rendering logic has been updated to conditionally display the text based on this prop, improving flexibility for different use cases. These changes enhance the user interface by providing an option for a more compact button design. _(2025-01-06)_

- Refactor AddButton and Resource components to improve user session handling

This commit updates the AddButton component to replace the 'data' prop with 'userData', enhancing clarity in user session management. The ResourceInteractions and Resource components have also been modified to pass the updated 'userData' prop, ensuring consistent access to user-specific information. Additionally, the loading state for collections is now based on the presence of itemData, improving the user experience during data fetching. These changes streamline the handling of user data across components, contributing to better maintainability and clarity. _(2025-01-06)_

- Enhance CollectionsList component to prioritize highlighted collections in sorting

This commit modifies the CollectionsList component to sort collections based on whether they are highlighted. Collections that are highlighted are now prioritized in the display order, improving visibility for users. This change enhances the user experience by making it easier to identify important collections at a glance. _(2025-01-06)_

- Refactor Profile component to enhance user collection management and item display

This commit refactors the Profile component by integrating a new ItemsList component for improved item management and display based on user collections. The UserCollection component has been replaced with CollectionsList, allowing for better selection and highlighting of collections. Additionally, the use of useSWR for data fetching has been implemented to enhance responsiveness. The overall structure and maintainability of the Profile component have been improved, providing a more seamless user experience when interacting with collections and items. _(2025-01-03)_

- Refactor EvidenceLibrary component to streamline resource management

This commit refactors the EvidenceLibrary component by removing unused imports and consolidating functionality. The ResourcesList and ContentActions components have been replaced with a new ResourcesView component, which integrates resource management and display features. Additionally, the ContentInteractions function has been updated to conditionally render the CollectionsList, improving the user experience. These changes enhance the overall structure and maintainability of the EvidenceLibrary component. _(2025-01-03)_

- Enhance Resource component with AddButton and CollectionsList integration

This commit introduces an AddButton component that allows users to select collections for items, enhancing the user experience. The AddButton utilizes a modal to display the CollectionsList, which shows the user's collections and supports selection. The integration of useSWR for data fetching and session management improves the responsiveness and interactivity of the component. Overall, these changes enhance the functionality of the Resource component by enabling better management of user collections. _(2025-01-03)_

- Add UserCollection component for displaying user collections _(2025-01-03)_

- Add CollectionsList component for displaying and managing user collections

This commit introduces a new CollectionsList component that allows users to view and search their collections. The component supports pagination and highlights selected collections, enhancing the user experience. It utilizes the Input component for search functionality and integrates the Pagination component for navigating through collection pages. Overall, this addition improves the management and visibility of user collections within the application. _(2025-01-03)_

- Refactor buildItemsQuery function to accept a dynamic URL and include collectionId parameter

This update modifies the buildItemsQuery function in utils.ts to accept a second parameter for the URL, allowing for more flexible query construction. Additionally, the function now includes the collectionId parameter in the query string, enhancing the ability to filter items based on specific collections. These changes improve the utility and adaptability of the query-building process in the application. _(2025-01-03)_

- Add ResourcesView component for managing and displaying user resources _(2025-01-03)_

- Add API routes for user item collections management

This commit introduces a new API route for managing user collections associated with items. The `GET` method retrieves collections for a specific item key, ensuring user authentication and returning the relevant collection IDs. The `POST` method allows users to add or update their collections, validating input data and handling conflicts appropriately. Additionally, it updates the item count in the user collection and refreshes the cache for improved performance. These changes enhance the functionality and user experience related to item collections in the application. _(2025-01-03)_

- Enhance ProfilePage component to include search parameters

This update modifies the ProfilePage component to accept search parameters as props, allowing for more dynamic data handling. The searchParams are now passed to the Profile component, improving the component's flexibility and enabling it to respond to query parameters effectively. _(2025-01-03)_

- Update createCollectionSchema to allow empty descriptions

This change modifies the createCollectionSchema to permit an empty string for the description field, enhancing flexibility for users when creating collections. The description remains optional, with a maximum length of 200 characters, ensuring that users can create collections without being required to provide a description. _(2025-01-03)_

- Integrate feature flag for login button visibility in Navbar component

This update introduces a feature flag to conditionally render the login button in the Navbar component based on the "login" feature flag. The useFeatureFlagEnabled hook is utilized to determine if the login functionality should be displayed, enhancing the Navbar's adaptability to different application states. This change improves user experience by ensuring that only relevant options are presented to users. _(2025-01-02)_

- Enhance Profile component with user collections and follow functionality

This update introduces a new UserCollection component for displaying user collections, along with a CreateCollectionModal for creating new collections. The FollowButton component has been added to manage user follow/unfollow actions, utilizing session validation and improved error handling. The Profile component has been refactored to integrate these features, enhancing user interaction and profile management. Additionally, the display logic has been updated to show the current user's collections and followers more effectively. _(2025-01-02)_

- Refactor LoginModal to utilize useModalError for improved error handling

This update replaces the previous error handling logic in the LoginModal component with the new useModalError hook. The refactor simplifies error message management and enhances the user experience by providing animated feedback for errors. Additionally, the import paths have been updated for better organization, and minor adjustments were made to the Logo component's structure for improved readability. _(2025-01-02)_

- Add useModalError hook for error handling in modals

This commit introduces a new custom hook, useModalError, which manages error messages in modal components. It includes functionality for displaying error messages with animations, debouncing the error message display, and providing a customizable error field component. The hook enhances user experience by providing visual feedback for errors in a structured manner. _(2025-01-02)_

- Add user follow functionality with session validation and error handling

Implemented a new API route for following users, including session validation to prevent unauthorized access and self-following. Utilized Zod for input validation and integrated database operations to handle follow/unfollow actions. Enhanced error handling for better user feedback on invalid requests. _(2025-01-02)_

- Enhance Select component by refining label styles and introducing placement options. Updated label class for consistency and added 'center' and 'left' placements for improved layout flexibility. _(2025-01-02)_

- Add Textarea component with customizable variants and default styles _(2025-01-02)_

- Enhance Button component styles by adding new 'card' variant and updating 'md' size properties for improved UI consistency. _(2025-01-02)_

- Fix user profile redirection in UserButton component to handle optional chaining for session.user.id _(2024-12-31)_

- Implement user profile redirection in UserButton component

- Added router functionality to navigate to the user profile page when the profile option is selected from the dropdown menu.
- Enhanced user experience by allowing direct access to user profiles from the Navbar. _(2024-12-31)_

- Add Profile component to display user information and liked posts _(2024-12-31)_

- Add ProfilePage component to display user profiles and liked posts _(2024-12-31)_

- Add ProfilePage component for user profile redirection _(2024-12-31)_

- Enhance ItemControls component to include LikeButton functionality

- Added LikeButton to the ItemControls component, allowing users to like items.
- Updated Interaction type to include 'like' and modified ButtonConfig to accommodate the new LikeButton.
- Configured LikeButton to be hidden from the dropdown menu for a cleaner UI.
- Improved code readability by refining the button configuration mapping logic. _(2024-12-30)_

- Refactor ResourceInteractions component to integrate LikeButton and streamline like functionality

- Removed inline like handling and replaced it with the new LikeButton component for improved modularity.
- Simplified the component structure by eliminating unnecessary state and session checks within ResourceInteractions.
- Enhanced code readability and maintainability by organizing imports and reducing complexity in the like handling logic. _(2024-12-30)_

- Add LikeButton component for user interaction with items

- Introduced a new LikeButton component that allows users to like or unlike items.
- Integrated session management to determine if an item is liked by the user.
- Utilized SWR for mutation handling to update the like status asynchronously.
- Enhanced user experience with loading states and appropriate icon feedback based on the like status. _(2024-12-30)_

- Refactor Resource component to improve code readability and conditional rendering

- Reformatted import statements for better organization.
- Added conditional rendering for the like button based on user session state.
- Enhanced overall structure and maintainability of the ResourceInteractions function. _(2024-12-30)_

- Refactor Logo component in Navbar for improved interactivity _(2024-12-30)_

- Enhance Navbar and LoginModal components for improved user authentication

- Refactored the Navbar component to include a more robust user authentication flow.
- Updated the LoginModal to handle user login and registration with error handling and animations.
- Integrated new icons for error feedback and improved UI elements for better user experience.
- Added functionality to manage login state and session handling more effectively.
- Enhanced the overall structure and readability of the code for maintainability. _(2024-12-30)_

- Implement user authentication with credentials provider

- Added a credentials provider to the NextAuth configuration for user sign-in and registration.
- Introduced validation schema using Zod for email and password inputs.
- Implemented user creation and retrieval functions with password hashing using bcrypt.
- Enhanced JWT handling to support session creation and management for authenticated users.
- Updated session callback to include user likes in the session object.

This commit enhances the authentication flow by allowing users to register and log in using email and password, improving overall user experience. _(2024-12-30)_

- Refactor item type definition in items.tsx

- Removed the import of the Creator type from the database schema.
- Introduced a new local Creator type definition within the items.tsx file.
- Enhanced type safety and clarity for the creator properties used in the component. _(2024-12-27)_

- Refactor session handling in Base component to utilize centralized authOptions configuration _(2024-12-27)_

- Enhance ResourceInteractions component with like functionality

- Added like button functionality using SWR mutation for user likes management.
- Integrated session handling to determine if an item is liked by the user.
- Updated UI to include loading state for the like button and improved layout with Tailwind CSS.
- Imported additional icons for visual feedback on like status. _(2024-12-27)_

- - Introduced a new `LoginModal` component to the `Navbar` for user authentication.
- Integrated `AIModal`, `GenericHeader`, and input fields for email and password.
- Added buttons for login, registration, and Google sign-in options.
- Updated `Navbar` to manage modal state and trigger the login modal on button press.
- Enhanced user experience by providing a dedicated login interface within the navigation bar. _(2024-12-27)_

- Update loading screen logic to include session validation

- Modified the condition in the LoadingScreen component to check for both loading status and session presence.
- Ensures that children are rendered only when feature flags are active and the user session is valid, improving user experience during loading states. _(2024-12-27)_

- Refactor AIHeader to use GenericHeader component

- Replaced ModalHeader with the new GenericHeader component for improved modularity.
- Updated the structure to pass necessary props and class names for styling.
- Enhanced the layout and maintainability of the AIHeader component. _(2024-12-27)_

- Add GenericHeader component for modal headers

- Introduced a new GenericHeader component in `src/components/features/modals/GenericHeader.tsx`.
- The component utilizes ModalHeader from NextUI and includes customizable content and styles.
- Integrated a close button with an icon for improved user interaction.
- Enhanced layout with Tailwind CSS for responsive design. _(2024-12-27)_

- Add 'danger' variant to Button component for improved styling options _(2024-12-26)_

- Integrate NextAuth session management into Base component. Added session retrieval to enhance user authentication handling and improve overall user experience across the application. _(2024-12-26)_

- Add 'danger' variant to Button component for enhanced styling options _(2024-12-26)_

- Integrate NextAuth session management into Providers component. Added SessionProvider to manage user sessions and updated LoadingScreen to conditionally render based on session status. This enhancement improves authentication handling and user experience across the application. _(2024-12-26)_

- Update AIControls component to enhance quote formatting in markdown. Modified regex to include trailing whitespace and ensure proper line breaks for quoted content, improving readability and user experience when processing markdown input. _(2024-12-26)_

- Enhance RootLayout by adding viewport settings for improved responsiveness and user experience across different screen sizes. This update complements the existing metadata, ensuring better adaptability to user preferences in light and dark modes. _(2024-12-26)_

- Removed metadata export from Base component _(2024-12-26)_

- Refactor GenerativeModal component to enhance user interaction and layout responsiveness. Updated selectedKeys handling for better adaptability based on screen size, and improved class names for visual consistency. This change also ensures a more intuitive experience when managing history items. _(2024-12-26)_

- Enhance RootLayout component with metadata for improved SEO and theme support. Added title, description, and theme color settings to optimize the application for different user preferences and enhance overall user experience. _(2024-12-26)_

- Refactor GenerativeModal component to improve user interaction and history management. Replaced inline state update with onAction prop for closing history, enhancing code clarity and maintainability. This change contributes to a more intuitive user experience when navigating history items. _(2024-12-25)_

- Refactor CacheProvider and LoadingScreen components to enhance theme adaptability and loading state management. Introduced tailwind-merge for conditional class application based on theme, improving visual consistency. Streamlined logo rendering logic in LoadingScreen for better responsiveness and user experience across different themes. _(2024-12-25)_

- Refactor Navbar component to improve theme adaptability and loading state management. Updated ThemeSwitcher and Logo functions to utilize tailwind-merge for conditional class application based on theme, enhancing visual consistency. Improved loading state handling for the logo and refined mobile theme switcher display, ensuring a more responsive and user-friendly navigation experience. _(2024-12-25)_

- Refactor Footer component to enhance logo loading and theme adaptability. Updated Logo function to manage loading state more effectively and utilize tailwind-merge for conditional class application based on theme. This change improves visual consistency and responsiveness of the footer across different themes. _(2024-12-25)_

- Update Item component to enhance button visibility with z-index adjustment. This change ensures the button remains prominent and accessible across different screen layers, improving user interaction and experience. _(2024-12-25)_

- Refactor Attachment and items components for improved responsiveness. Updated class names to enhance layout adaptability on different screen sizes, including adjustments to width and margin properties. This change ensures a more consistent and user-friendly presentation of item details across various devices. _(2024-12-25)_

- Enhance CopyButton component for improved responsiveness on larger screens. Updated className to include additional padding and aspect ratio adjustments for better layout adaptability. This change ensures a more consistent user experience across different screen sizes. _(2024-12-25)_

- Update Footer component to improve text wrapping for better display on various screen sizes. Added 'break-all' and 'text-wrap' classes to the value span, enhancing readability and responsiveness in the footer layout. _(2024-12-25)_

- Refactor ItemControls component to enhance button configuration and responsiveness. Introduced a dynamic button rendering approach using useMemo for better performance and maintainability. Added a dropdown menu for mobile users to access controls, improving usability across different screen sizes. This update streamlines the interaction with item actions and enhances the overall user experience. _(2024-12-25)_

- Refactor Item component layout for improved responsiveness. Adjusted padding and flex direction in related items section to enhance adaptability across different screen sizes. This update ensures a more consistent and user-friendly presentation of item details. _(2024-12-25)_

- Enhance CopyButton in Resource component with shrinkOnMobile prop for improved responsiveness. This update allows the button to adapt better on mobile devices, enhancing user experience across different screen sizes. _(2024-12-25)_

- Refactor CopyButton component to use forwardRef for improved flexibility. Updated the component to accept a ref, enhancing its integration with parent components. This change allows for better control over the button element, improving usability and customization options. _(2024-12-25)_

- Refactor ItemRow component for improved layout responsiveness. Updated the flex container to support both row and column layouts, enhancing adaptability across different screen sizes. Adjusted className for better width handling, ensuring consistent presentation of item details. _(2024-12-25)_

- Enhance CopyButton component with additional props for improved styling and responsiveness. Added className and shrinkOnMobile props to allow for better customization and layout adaptability. Updated button rendering to conditionally display text based on copy state, enhancing user experience across different screen sizes. _(2024-12-25)_

- Refactor LanguageSwitcher in Navbar component to accept className prop for improved styling flexibility. Updated usage in Navbar to conditionally apply classes for responsive design, enhancing layout adaptability across different screen sizes. _(2024-12-25)_

- Enhance AIControls component to support advanced content transformation. Updated markdown handling to convert custom quote, page, and section tags into formatted text. Improved HTML processing to retain tag structure while stripping unnecessary div wrappers. This update enhances content export options and improves user experience in content management. _(2024-12-23)_

- Add AIControls component for enhanced content management _(2024-12-23)_

- Integrate CopyButton into GenerativeModal for enhanced copy functionality. Updated button implementation to utilize CopyButton component, improving code consistency and user experience. Adjusted className for better visual feedback on hover with transition effects. _(2024-12-23)_

- Refactor LoadingScreen component for improved clarity and consistency. Renamed 'mounted' to 'isMounted' for better readability, and updated the className to use 'bg-background_light' for light mode support. This change enhances the maintainability of the Providers context by standardizing naming conventions. _(2024-12-23)_

- Update CopyButton in Resource component to include customizable text for copy functionality. This change enhances user experience by allowing localized messages for copy actions, ensuring consistency across the interface. _(2024-12-23)_

- Update CopyButton in ItemControls to support customizable text for copy functionality. Added localization for copy link messages, enhancing user experience and consistency across the interface. _(2024-12-23)_

- Enhance CopyButton component to support customizable copy content and button text. Added optional props for content, text, and textOnCopy, allowing users to specify what gets copied and how the button displays its state. This improves flexibility and user experience in copying functionality. _(2024-12-23)_

- Update localization files to standardize copy link messages. Changed "copied" to "linkCopied" and added "copy" key across multiple language files (ar.json, cn.json, de.json, en.json, fr.json, hi.json) for improved consistency in user interface messaging. _(2024-12-23)_

- Refactor Navbar component to streamline imports and enhance code clarity. This update removes unused imports, consolidates related imports, and improves the overall structure of the Navbar implementation, contributing to better maintainability and readability. _(2024-12-20)_

- Refactor GenerativeModal component to update import paths and enhance layout. This commit modifies the import statement for the AIMarkdown component and adjusts the layout styles for ModalContent and ScrollShadow, improving the overall structure and responsiveness of the GenerativeModal. _(2024-12-20)_

- Add Markdown component for enhanced text formatting and highlighting

This commit introduces a new Markdown component that utilizes ReactMarkdown and remark-gfm for rendering markdown content. It includes custom rehype wrappers for highlighting quotes, pages, and sections with specific styles. The ChatModal component has been updated to import the new AIMarkdown component, improving the structure and maintainability of the codebase. _(2024-12-20)_

- Refactor AiButton component to enhance AI interaction management and streamline code. Removed unused imports and variables, integrated ModelSelector for model selection, and utilized useAIFeature for managing summarize and explain functionalities. Updated dropdown items for improved user experience in AI interactions. This update improves maintainability and clarity of the AiButton implementation. _(2024-12-20)_

- Refactor GenerativeModal component to remove unused imports and streamline code. This update enhances maintainability by cleaning up the import statements and improving overall clarity of the component's implementation. _(2024-12-20)_

- Refactor ChatModal component to streamline code and improve functionality. Removed unused imports and variables, simplified error handling, and adjusted API request body structure. This update enhances maintainability and clarity of the ChatModal implementation. _(2024-12-20)_

- Add ModelSelector component for AI model selection _(2024-12-20)_

- Add AIDropdownItems component for AI feature interactions

This commit introduces a new AIDropdownItems component that provides a set of interactive dropdown items for AI features, including options to change models, summarize, explain, and chat with AI. Each item is equipped with labels, descriptions, and click handlers to enhance user experience and facilitate AI interactions. _(2024-12-20)_

- Enhance GenerativeModal and AiButton components for improved AI history management. Updated GenerativeModal to include a Listbox for selecting history items, added delete and export functionality, and improved content display logic. Refactored AiButton to manage AI history using local storage, enabling persistent history tracking for summarize and explain actions. Enhanced useAIStream hook to support completion updates with history management. This update improves user experience and maintainability of AI interactions. _(2024-12-19)_

- Refactor AIModal component to update shadow styling. Changed shadow class from 'shadow-accent' to 'shadow-none' for improved visual consistency. This update enhances the component's appearance while maintaining its functionality. _(2024-12-19)_

- Refactor QuoteHighlight component in Markdown.tsx to replace blockquote with span for improved styling consistency. This change enhances the component's structure while maintaining the intended visual presentation. _(2024-12-19)_

- Refactor CollectionCategory component to utilize useMemo for expanded state management. This change improves the handling of expansion states by integrating global context, enhancing performance and maintainability. Additionally, updated the style logic for better readability and ensured conditional rendering for showMore functionality based on scroll height. _(2024-12-19)_

- Refactor CacheProvider in Providers.tsx to include globalExpanded state management. This update enhances the context provider by allowing for better control over expansion states, improving the overall functionality and maintainability of the component. _(2024-12-19)_

- Refactor AiButton component in Item.tsx to utilize useRef for improved state management. Added setCompletion functions for summary and explain responses, enhancing control over AI interactions. Updated model selection logic to reset completions, improving user experience and maintainability. _(2024-12-19)_

- Refactor CollectionsList component to improve structure and feature flag integration. Introduced InnerCollectionList for better separation of concerns, enhancing readability and maintainability. Updated imports and optimized rendering logic based on feature flags for collections and years dropdown. This change streamlines the component's functionality and improves user experience. _(2024-12-17)_

- Enhance Item component with feature flag support and animations. Integrated framer-motion for smooth transitions in the AiButton component. Added conditional rendering for AI features and related items based on feature flags, improving user experience and maintainability. _(2024-12-17)_

- Update package dependencies and enhance Providers component with feature flag support. Added 'posthog-node' package, and refactored Providers to include a loading screen and feature flag context for improved user experience and analytics tracking. _(2024-12-17)_

- Update global styles to improve layout and user experience. Added overflow-x: hidden to body to prevent horizontal scrolling. _(2024-12-17)_

- Refactor CollectionCategory component to include previous expansion state in effect dependencies. This change ensures that the component correctly responds to updates in the collection key and previous expansion states, improving state management and user experience in collection displays. _(2024-12-16)_

- Update config.json to refine PDF and quote handling rules. Simplified page number accuracy guidelines, emphasizing the exclusive use of the `page` property from `fullTextPDF` for citations. Enhanced quote formatting requirements and clarified content structure rules to improve integration and flow of quotes within text. This update aims to ensure consistency and accuracy in AI-generated responses. _(2024-12-16)_

- Refactor CollectionCategory and CacheProvider components to integrate previous expansion state management. Added CacheContext to manage expansion states for collections, improving user experience by maintaining UI state across renders. Updated CollectionCategory to utilize context for showMore state, enhancing performance and consistency in collection display. _(2024-12-16)_

- Refactor AiButton component to utilize local storage for model selection. Updated state management to persist the selected AI model across sessions, enhancing user experience and consistency in AI interactions. _(2024-12-16)_

- Enhance GenerativeModal and AiButton components with error handling and improved user feedback. Added error prop to GenerativeModal for displaying error messages with animations. Updated AiButton to pass error information from useAIStream, ensuring better error management in AI interactions. This change improves user experience by providing clear feedback during AI processing. _(2024-12-16)_

- Update config.json to emphasize critical language response requirement. Changed language response instruction to highlight exclusivity in specified locale, enhancing clarity for AI interactions. _(2024-12-16)_

- Refactor ChatModal and GenerativeModal to utilize AIMarkdown component for enhanced Markdown rendering. Updated message display in ChatModal and replaced Markdown with AIMarkdown in GenerativeModal for improved text formatting. This change streamlines the handling of custom highlights and quotes, enhancing the overall user experience. _(2024-12-16)_

- Implement AIMarkdown component with custom highlight and quote wrappers. Added support for QUOTE, PAGE, and SECTION tags with styled rendering. Integrated remark-gfm for enhanced Markdown parsing. This addition improves text formatting and user experience in AI features. _(2024-12-16)_

- Refactor AI route to integrate proofreader functionality and enhance text generation. Updated config with detailed quote and page number rules. Improved highlight components in GenerativeModal for better formatting and user experience. Adjusted search attributes for documents in items.tsx. _(2024-12-15)_

- Added page and section wrapping stype. Added unist-util-visit dependency and integrated ScrollShadow component in ChatModal and GenerativeModal for improved scrolling behavior. Removed console logs from ChatModal and EvidenceLibrary for cleaner code. _(2024-12-13)_

- New AIHeader component _(2024-12-13)_

- Changed some Resource layout styles for better integration in other pages _(2024-12-13)_

- New custom AIModal component _(2024-12-13)_

- Refactor ItemControls and Item components to integrate itemData prop for enhanced functionality. Updated UI layout for better user experience, added CopyButton for copying item details, and improved localization support. Adjusted button sizes and styles for consistency. _(2024-12-12)_

- Refactor ResourceInteractions component to integrate CopyButton for improved link copying functionality. Enhanced UI layout and maintained localization support for user interactions. _(2024-12-12)_

- Add CopyButton component for copying item links with localization support _(2024-12-12)_

- Style env is now public so it can be accessed from the frontend as well, changed capitalization on the language switcher in the default style _(2024-12-12)_

- Enhance Resource component with copy link functionality and improved UI interactions. Added ResourceInteractions for clipboard actions, integrated locale support, and refined layout for better user experience. _(2024-12-12)_

- Attachment component localization _(2024-12-12)_

- Added success color to Button variant _(2024-12-12)_

- Added posthog event captures to view and download buttons _(2024-12-12)_

- Enhance localization support in NotFound and Item components

- Updated NotFound component to utilize translations for the "page not found" message.
- Modified Item component to display localized message for "item not found".
- Added new translation keys for "pageNotFound" and "itemNotFound" in multiple language JSON files (Arabic, Chinese, German, English, French, Hindi) to support improved user experience across different locales. _(2024-12-12)_

- Refactor Navbar component to enhance localization support by importing Link from custom routing module _(2024-12-12)_

- Refactor Footer component to improve localization support by importing Link from custom routing module _(2024-12-12)_

- Enhance EvidenceLibrary component with suppressHydrationWarning for improved SSR compatibility

- Added suppressHydrationWarning to <h2> and <span> elements to prevent hydration errors in server-side rendering.
- Ensured consistent rendering behavior across different locales and improved overall component stability. _(2024-12-12)_

- Update EvidenceLibrary component styles for better RTL support _(2024-12-12)_

- Item component localization _(2024-12-12)_

- Refactor EvidenceLibrary component for improved readability and functionality

- Updated imports to include useContext and useFormatter for better state management and formatting.
- Enhanced ContentInteractions to improve JSX structure and readability.
- Implemented caching logic for items data using CacheContext.
- Adjusted modal and select item rendering for cleaner code.
- Added null checks and improved handling of data in various components.
- Ensured consistent formatting of displayed item counts.
- Minor style adjustments for better UI consistency. _(2024-12-12)_

- Implement CacheProvider in Providers component for improved state management

- Introduced CacheContext and CacheProvider to manage caching state.
- Updated Providers component to wrap children with CacheProvider.
- Enhanced imports by adding useRef and useState for cache handling.
- Maintained existing PostHog initialization and routing functionality. _(2024-12-12)_

- Refactor Item components to pass router prop for improved routing functionality

- Updated ItemControls, ItemRow, and Item components to accept and utilize the router prop from useRouter.
- Enhanced valueFormatter to include router in relevant formatting functions.
- Cleaned up imports and adjusted function signatures for consistency. _(2024-12-12)_

- Update CollectionsList component to include null check for facetDistribution in Skeleton loading state _(2024-12-12)_

- Build push _(2024-12-11)_

- EvidenceLibrary translations, changed label style due to some words in other languages being too big _(2024-12-11)_

- Disabled some Sekeleton styles in rtl _(2024-12-11)_

- Changed Select variant styles _(2024-12-11)_

- Navbar translations, fixed invisible navigations in mobile _(2024-12-11)_

- LanguageSwitcher component in the Navbar _(2024-12-11)_

- Added Dropdown custom variant _(2024-12-11)_

- Integrate internationalization support with next-intl; add locale-based routing and translations and added posthog provider.

- Updated `next.config.mjs` to include `next-intl` for internationalization.
- Added middleware for locale handling in `src/middleware.ts`.
- Created locale-specific layouts and pages for `en`, `de`, and `ar` in the `src/app/[locale]` directory.
- Implemented translations for UI components and navigation links in `src/messages`.
- Refactored routing logic to support locale-based redirection and path handling.
- Enhanced the `Footer` and `Navbar` components to utilize translations.
- Updated `package.json` and `package-lock.json` to include new dependencies for internationalization. _(2024-12-10)_

- Build push _(2024-12-09)_

- Enhance styling and configuration options; add support for dynamic logo loading

- Updated `.env.example` to include a new `STYLE` variable for theme customization.
- Modified `tailwind.config.ts` to generate color variants based on the selected style.
- Removed unused logo files and adjusted logo loading in `Footer` and `Navbar` components to reflect the new style structure.
- Updated `links.ts` to support different navigation links based on the selected style.
- Refactored `useDebounce` hook and various components to improve performance and maintainability.
- Added Montserrat font option in `layout.tsx` for better typography control. _(2024-12-09)_

- Added logos folder for style switching _(2024-12-09)_

- Changed scrollbar style _(2024-12-09)_

- Changed chip design, hid numitems from collection list _(2024-12-09)_

- Build push _(2024-12-09)_

- Enhance collection components to support facet distribution

- Added `facetDistribution` prop to `CollectionCategory`, `CollectionHierarchy`, and `CollectionsList` components for improved facet handling.
- Updated rendering logic in `CollectionHierarchy` to conditionally display checkboxes based on facet distribution.
- Implemented filtering of facet distribution in `CollectionsList` to ensure only relevant facets are shown.
- Integrated `facetDistribution` into `EvidenceLibrary` for consistent data handling across components. _(2024-12-09)_

- Changed IIEP dark mode design to match the rest of the icons _(2024-12-09)_

- Refactor YearPicker component in CollectionsList to use Input for year selection and integrate debouncing. Updated config to toggle dropdown visibility for year selection. Cleaned up code for better readability and maintainability. _(2024-12-09)_

- Remove onClear handler from Autocomplete in YearPicker component _(2024-12-06)_

- Build commit _(2024-12-06)_

- Add year range filtering to CollectionsList and EvidenceLibrary components

- Introduced YearPicker component for selecting publication years.
- Implemented range selection with a switch for exact year or year range.
- Updated CollectionsList to handle range changes and pass them to parent components.
- Modified EvidenceLibrary to support range filtering in item queries.
- Adjusted buildItemsQuery utility to include range in API requests. _(2024-12-06)_

- Autocomplete component variant _(2024-12-06)_

- Resource component now displays the publication date instead of the added date _(2024-12-06)_

- Cleaned up some code and tweaked some ui _(2024-12-06)_

- Build commit _(2024-12-06)_

- Build push _(2024-12-06)_

- Integrate Tailwind CSS Typography plugin and refine AIModal component: added typography support in Tailwind config, updated SectionTitle for better styling, and improved Markdown rendering with reduced spacing between paragraphs. _(2024-12-06)_

- Enhance ChatModal functionality: added send button with icon, improved initial assistant message, and focused input on render. Updated layout for better responsiveness and user experience. _(2024-12-06)_

- Added startContent prop to SectionTitle component for customizable content rendering _(2024-12-06)_

- Exported Attachment to a separate component, and fixed some dependecy warnings _(2024-12-05)_

- Build push _(2024-12-05)_

- Exported chat modal and other ai modals to separate components to eliminate repetition, added markdown support to ai responses _(2024-12-05)_

- Attachments display ui _(2024-12-05)_

- Build commit _(2024-12-05)_

- Build commit _(2024-12-03)_

- Fixed some ui bugs and cleaned up some code _(2024-12-03)_

- Refactor and clean up project structure: removed unused config.toml, updated Tailwind and TypeScript configurations, and improved component organization. Introduced new collection and item components, optimized API routes, and enhanced layout with suspense handling. Added global styles and utility classes for better design consistency. _(2024-12-02)_

- Resource component changes: In Progress tag only shows up when supposed to, now displays the institution when available, if not a truncated concatenated authors list _(2024-11-29)_

- Fixed key bug on creators listing, changed theme button behavior to filter with the entire ancestry _(2024-11-29)_

- Fixed animation bug on the see more button _(2024-11-29)_

- Added ancestry calculation to buildHierarchy _(2024-11-29)_

- Passed next router to the nextuiprovider _(2024-11-28)_

- Fixed build error _(2024-11-28)_

- Help button now displays the help modal _(2024-11-28)_

- Some components folder restructuring _(2024-11-28)_

- New help modal component _(2024-11-28)_

- Fixed accent button text color _(2024-11-28)_

- Typography components for the help section _(2024-11-28)_

- New transparent variant for button _(2024-11-27)_

- Resource component now uses types from the api file _(2024-11-27)_

- Slight mobile tweaks _(2024-11-27)_

- Decreased resource padding in mobile _(2024-11-27)_

- Changed home page style in mobile _(2024-11-27)_

- Cleaned up unneeded styles in input _(2024-11-27)_

- Changed button style in mobile _(2024-11-27)_

- Changed footer style in mobile _(2024-11-27)_

- Navbar mobile responsiveness _(2024-11-27)_

- Collections show more button _(2024-11-26)_

- Footer uses the new card color _(2024-11-26)_

- Added new tailwind color for the collections background _(2024-11-26)_

- Fixed resource anchor being half width on mobile _(2024-11-26)_

- Navbar mobile responsiveness _(2024-11-26)_

- Changed in progress div style _(2024-11-25)_

- Navbar responsiveness wip _(2024-11-25)_

- Evidence library responsiveness _(2024-11-25)_

- Programmes component responsiveness _(2024-11-25)_

- Footer responsiveness _(2024-11-25)_

- Layout file reponsiveness _(2024-11-25)_

- Select variant style changes _(2024-11-25)_

- Now using custom skeleton variant, and smoother page switching _(2024-11-20)_

- Skeleton custom variant _(2024-11-20)_

- Changed nexui theme focus color to the accent orange color _(2024-11-20)_

- Separated navbar and footer from the page into the layout _(2024-11-20)_

- Fixed theme state hydration errors _(2024-11-20)_

- Disabled theme change transitions _(2024-11-20)_

- Light theme colors and theme switching _(2024-11-19)_

- Navbar light theme _(2024-11-19)_

- Setting up next-themes _(2024-11-19)_

- Added pagination and buttons to the page _(2024-11-19)_

- Custom Pagination component variants _(2024-11-19)_

- New button variant for chips _(2024-11-19)_

- Tertiary select hover color fixed _(2024-11-19)_

- Added resource number row alongside new card and switch components _(2024-11-19)_

- Custom card variant _(2024-11-19)_

- Custom switch variant _(2024-11-19)_

- New custom SelectItem variant, removed styles from the page file _(2024-11-19)_

- Tertiary Select color variant _(2024-11-19)_

- Moved styles to custom variants _(2024-11-19)_

- Changed button roundness and color variant names _(2024-11-19)_

- New input variant _(2024-11-19)_

- Select new variants, sizes and colors _(2024-11-19)_

- Select added to the main page, search bar select wip _(2024-11-14)_

- Custom Select variant _(2024-11-14)_

- Programmes component _(2024-11-14)_

- Now displaying multiple Resource cards to showcase proper layout height scaling _(2024-11-14)_

- Custom button, footer, resource card _(2024-11-14)_


### 🐛 Bug Fixes

- Fix potential null reference in CollectionsList hierarchy rendering _(2025-03-04)_

- Fix potential undefined questions array in ChatModal _(2025-02-17)_

- Fixed unnecessary loading state on LoginModal logo _(2025-01-30)_

- Fixed LanguageSwitcher not being centerd _(2025-01-30)_

- Fixed icorrect autoCorrect value, added label for the Search icon _(2025-01-29)_

- Fixed children not being passed properly to the createElement call _(2025-01-27)_

- Fixed wrong check for PDF text content to embed metadata when its not supposed to be there _(2025-01-20)_

- Fixed spacing on OpenDevEd Navbar _(2025-01-14)_

- Fixed some inconsistent spacings _(2025-01-11)_

- Fixed duplicate items showing up in the embeddings endpoint _(2025-01-02)_

- Fixed children being passed as a prop _(2024-12-27)_

- Fixed missing Locale in ai endpoint _(2024-12-16)_

- Fixed missing key _(2024-12-13)_

- Fixed missing keys _(2024-12-13)_

- Fixed summaries and explanations being prompted twice _(2024-12-13)_

- Fixed accordions disappearing when closed _(2024-12-12)_

- Fixed wrong Skeleton in the footer _(2024-12-11)_

- Fixed /[lang] redirecting to the en page every time _(2024-12-11)_

- Fixed resource count loading skeleton _(2024-12-09)_

- Fixed some weird author name display behaviors _(2024-12-09)_

- Fixed line not breaking in url formatter _(2024-12-06)_

- Fixed Creator type not accounting for potentially having only a name instead of a first name and a last name _(2024-11-29)_

- Fixed show more calculation bug when the collection is expanded _(2024-11-27)_

- Fixed hydration warnings due to using usemediaquery _(2024-11-27)_

- Fixed optional assertion in the date _(2024-11-26)_

- Fixed date sort being reversed _(2024-11-25)_

- Fixed Resource data not wrapping _(2024-11-14)_


### 💼 Other Changes

- Merge pull request #2 from OpenDevEd/sitemap-test

Sitemap test _(2025-03-10)_

- Merge pull request #1 from OpenDevEd/fixes

Fixes _(2025-03-09)_

- Conditionally render filters based on feature flags and environment settings _(2025-03-05)_

- Make country facet optional based on environment variable _(2025-03-05)_

- Conditionally disable related items based on environment flag _(2025-03-05)_

- Make default locale configurable via environment variable _(2025-03-04)_

- Support multi-value institution in BibTeX export _(2025-03-01)_

- Configure Supabase image proxy and update sitemap image handling _(2025-02-28)_

- Disable SWR revalidation on focus for item data fetching _(2025-02-26)_

- Initialize empty collections data for loading item state _(2025-02-24)_

- Configure nuqs package in package.json _(2025-02-17)_

- Migrate useItemsList to use nuqs for query state management _(2025-02-17)_

- Now using paramsState and queryParams in useHierarchy to reduce repetition _(2025-02-14)_

- Filter items to only include those in user's collections in getProfile _(2025-02-12)_

- Refine DialogModal styling by removing shadow and rounding _(2025-01-31)_

- Code clean-up and repleacing onClick with onPress _(2025-01-19)_

- Reverted temporary Collections Hierarchy display _(2025-01-17)_

- FormatDate function now displays time as well if its not midnight _(2025-01-17)_

- Deleted seemingly unnecessary catch all page _(2025-01-16)_

- New useStatus hook _(2025-01-16)_

- Code cleanup _(2025-01-15)_

- Now displaying correct last update datetime _(2025-01-15)_

- Reordered export and copy options _(2025-01-13)_

- Now using React Compiler _(2025-01-13)_

- Changed heart icons to bookmark icons and the like terminology to bookmarks _(2025-01-10)_

- Upgraded to Next.js 15, Next UI 2.6.11, and Auth.js _(2025-01-10)_

- Temporarily reverted the User Collections sort logic _(2025-01-06)_

- Moved authentication from actions as signin is a client only function _(2025-01-02)_

- Schema fixes _(2024-12-27)_

- Commented out the document retrieval logic in sitemap.ts to prevent potential performance issues. This change is part of ongoing optimizations for handling large datasets. _(2024-12-15)_

- Summaries and Explanations now support multi models _(2024-12-13)_

- File no longer needed _(2024-12-13)_

- Setting up multi model state structure _(2024-12-13)_

- Clear search parameters from URL in ResourceInteractions for clipboard functionality _(2024-12-12)_

- Stream functions are now provided keys as arguments instead of the data json _(2024-12-12)_

- Logo now takes to the library page _(2024-12-12)_

- PostHog reverse proxy _(2024-12-12)_

- Disabled sitemap generation due to it being too big _(2024-12-11)_

- Resource translations _(2024-12-11)_

- ItemRow translations _(2024-12-11)_

- ItemControls translations _(2024-12-11)_

- CollectionsList translations _(2024-12-11)_

- CollectionCategory translations _(2024-12-11)_

- Changed collection config structure to be on a index basis _(2024-12-11)_

- Installed rtl detect package and right to left detection _(2024-12-11)_

- Increased limit on sitemap generation _(2024-12-09)_

- Disabled the display of the title row _(2024-12-09)_

- Sitemap creation _(2024-12-09)_

- Changed search endpoint behavior, now the facets use meilisearch facets and are matched using AND operations, and returns the meilisearch facetDistribution object. Changed the ItemsGetResponse type to reflect that. _(2024-12-09)_

- Exported year and year range constants to a separate file _(2024-12-09)_

- Disabled the display of year and fullNames array in the item page _(2024-12-06)_

- Access date now properly formatted with the same function as the date _(2024-12-06)_

- Now bringing in search params from the server to avoid using Suspense due to the latter having a slight delay on the page's first load _(2024-12-06)_

- Changed index location to env file _(2024-12-05)_

- Loading state to prevent user from typing in the middle of a response _(2024-12-05)_

- Configurable meilisearch index _(2024-12-03)_

- Temporarily disabled static params _(2024-12-03)_

- Exported item fetching behavior to a separate function _(2024-12-03)_

- Small fixes _(2024-11-29)_

- Changed helpmodal size _(2024-11-29)_

- Now using cached getCollections function to provide collection data in the item endpoint _(2024-11-29)_

- Cached collection endpoint since it realistically never changes _(2024-11-29)_

- Created article page for items, wip _(2024-11-28)_

- Escaped quotes in the help modal _(2024-11-28)_

- Changed prettier config to use tabs _(2024-11-28)_

- Singular item endpoint _(2024-11-28)_

- Changed some type names and contents for consistency across endpoints _(2024-11-28)_

- Aadd search scope and attribute sort functionality to the frontend, now using constants and types from the api file, fixed search clearing not sending a request _(2024-11-27)_

- Collections lib file now uses types from the api type file _(2024-11-27)_

- Collections endpoint now uses the types from the file _(2024-11-27)_

- Exported items types to a types file, and constants to a constants file _(2024-11-27)_

- Exported collection types to a types file _(2024-11-27)_

- Matching schemas with the synchronization repo _(2024-11-27)_

- Collection filter chips for easy access _(2024-11-26)_

- Some eslint rules excluded _(2024-11-26)_

- Page wrapped in a suspense boundary due to the use of search params _(2024-11-26)_

- UseHierarchy now resets the collections when passed an empty string _(2024-11-26)_

- Search fully dependent on param state now with debounces for maximum performance _(2024-11-26)_

- Navbar hamburger icon animated switching based on open state _(2024-11-26)_

- UseDebounce hook _(2024-11-26)_

- Dynamically changing the pagination siblings based on the breakpoint _(2024-11-26)_

- Usebreakpoint hook using usemediaquery _(2024-11-26)_

- No-scrollbar class added to globals.css _(2024-11-25)_

- Exported hierarchy state logic to a hook _(2024-11-25)_

- Meilisearch host now imported from the env file, added .env.example file _(2024-11-25)_

- Meilisearch installed _(2024-11-25)_

- Filtering collections out based on the enabled config _(2024-11-25)_

- Installed toml package _(2024-11-22)_

- Schema fixes, relations werent being included _(2024-11-22)_

- Collection hierarchy logic exported to a separate file for use in the backend _(2024-11-22)_

- Collections state management _(2024-11-22)_

- UseParamsState hook to facilitate using params as state _(2024-11-22)_

- Collection data fetching and tree listing _(2024-11-21)_

- Collections endpoint _(2024-11-21)_

- Attachments and notes excluded from the items endpoint _(2024-11-21)_

- Imported schema changes from sync repo _(2024-11-21)_

- Abstract toggle logic _(2024-11-20)_

- Matching the item schema with the synchronization repo _(2024-11-20)_

- Home page date fetching and pagination _(2024-11-20)_

- Items list fetching endpoint _(2024-11-20)_

- Home page refactored _(2024-11-20)_

- Hid the chips row for now _(2024-11-20)_

- Made pagination text smaller _(2024-11-19)_

- Resource chips added to home page _(2024-11-19)_

- Next.js project initialized with NextUI, navbar and footer wip _(2024-11-13)_


### 🔄 Refactoring

- Refactor image and download URL handling for attachments _(2025-03-09)_

- Refactor sitemap generation to check environment variable before fetching items _(2025-03-05)_

- Refactor facet list hook to be more generic and flexible _(2025-03-05)_

- Refactor runScreening to process items in parallel with dynamic field mapping _(2025-02-26)_

- Refactor runScreening function with const declaration for result variable _(2025-02-26)_

- Refactor search parameter handling and simplify item retrieval logic _(2025-02-24)_

- Refactor query parameter handling in utils using searchParams utilities _(2025-02-17)_

- Refactor Profile page with new useItemsList hook and collection handling _(2025-02-13)_

- Refactor authentication flow to handle errors gracefully

- Updated authorize function to return error objects instead of throwing exceptions
- Modified NextAuth config to handle authorization errors
- Simplified authentication logic in auth.ts to check for error responses _(2025-01-28)_

- Refactor metadata generation in page.tsx for improved item handling and error management

- Introduced a new function `getPages` to normalize and extract first and last page numbers from a string.
- Enhanced `generateMetadata` function to handle cases where item data is missing, returning a 404 response when necessary.
- Refactored item data access to use a single `item` variable, improving readability and reducing redundancy.
- Updated citation fields to directly reference item properties, ensuring accurate metadata generation.
- Improved Open Graph metadata handling to reflect changes in item structure and ensure proper rendering. _(2025-01-19)_

- Refactor collection retrieval in API to utilize caching

- Replaced direct calls to getCollections with getCachedCollections in both the collections and item routes, enhancing performance by leveraging the caching mechanism.
- Streamlined the getCollections function to remove unnecessary console logging and improve clarity.
- Introduced convertItem function to enrich item data with citation information, improving the overall data structure returned by the API. _(2025-01-17)_

- Refactor metadata generation in page.tsx to utilize getExtraValues utility

- Introduced getExtraValues to extract additional citation information from the item’s extra field, improving the handling of DOI, ISBN, ISSN, and PMID.
- Updated citation fields to fallback on extracted values, enhancing the robustness of metadata generation.
- Streamlined the process of gathering citation data, contributing to better data integrity and user experience. _(2025-01-17)_

- Refactor sitemap generation logic to simplify locale handling. Removed unnecessary locale mapping and adjusted item distribution calculations for improved performance. Updated URL construction to eliminate redundant locale paths, enhancing sitemap structure. _(2025-01-16)_

- Refactor middleware and routing configuration for improved path matching. Updated middleware matcher to exclude specific paths and allow locale-prefixed user routes. Added 'localePrefix' option in routing configuration for enhanced localization handling. _(2025-01-16)_

- Refactor item retrieval API endpoints to improve search filtering and response handling. Updated GET methods in route.ts files to utilize new searchIndex parameters and introduced getProfileSearchFilter for enhanced user-specific filtering. This change streamlines the logic for handling collections and improves the overall response structure. _(2025-01-15)_

- Refactor links.ts to utilize LinksList from database schema, enhancing type consistency and streamlining the links structure. _(2025-01-15)_

- Refactor actions.ts to enhance item conversion and search filtering. Introduced getProfileSearchFilter for improved user-specific filtering based on likes and collections. Updated convertItem to handle multiple items and added downloadItems for batch retrieval. Streamlined searchIndex to utilize finalFilters for cleaner query construction. This refactor improves code organization and enhances functionality for item management. _(2025-01-15)_

- Refactor user profile retrieval to include itemsCollections and filter out soft-deleted likes

This commit enhances the getProfile function by introducing an itemsCollections property that organizes user-specific collections and their timestamps. It also updates the likes retrieval logic to exclude soft-deleted items, ensuring data integrity. The changes improve user session management and provide a more comprehensive user profile response. _(2025-01-06)_

- Refactor like filtering in API to exclude soft-deleted items

This commit updates the GET request handler in the user items API to filter out likes that have been marked as deleted. The change ensures that only active likes are considered in the response, improving data integrity and user experience when retrieving user-specific items. _(2025-01-06)_

- Refactor like handling in API to support soft deletes and caching

This commit updates the POST request handler in the like API to implement soft delete functionality using a 'deleted' column in the userToLikes schema. The logic now utilizes an upsert operation to insert or update likes, allowing for toggling the 'deleted' state. Additionally, it enhances caching by updating the cachedUserLikes with the latest like information, improving performance and user experience. _(2025-01-06)_

- Refactor item search API to utilize new searchIndex function for improved querying

This update replaces the previous search implementation with a new `searchIndex` function, streamlining the search process by integrating pagination, sorting, and filtering capabilities directly into the API. The `formatRange` function has been removed, and the API now directly handles the response from the search index, enhancing performance and simplifying the code structure. Overall, these changes improve the flexibility and efficiency of item retrieval in the application. _(2025-01-03)_

- Refactor actions.ts to enhance search functionality and profile retrieval

This update introduces a new `searchIndex` function that allows for more dynamic searching with pagination, sorting, and filtering options. The `formatRange` helper function is added to handle date range filtering. Additionally, the `getProfile` function is refactored for improved readability and efficiency in fetching user data, including followers, following, and likes. These changes enhance the overall performance and flexibility of user-related data retrieval in the application. _(2025-01-03)_

- Refactor authentication configuration to integrate additional user data fields. Updated session model to include following, followers, and collections, and enhanced credential authorization logging for better debugging. This change improves user profile management and aligns with recent schema updates. _(2025-01-02)_

- Refactor getProfile function to include following, followers, likes, and collections data in a single transaction. Integrate userToFollow and userCollection queries for improved user profile management. _(2025-01-02)_

- Refactor static page generation and item retrieval logic. Updated generateStaticParams to fetch specific fields and support locale mapping for static pages. Switched from getItem to getCachedItem for improved data retrieval in ItemPage, ensuring better performance and consistency in handling item data. _(2024-12-23)_

- Refactor sitemap generation logic to improve handling of localized URLs. Introduced a new function to fetch items from Meilisearch and updated the sitemap function to generate sitemaps based on locale-specific URLs. This change enhances the scalability of sitemap generation and ensures accurate last modified timestamps for each entry. _(2024-12-16)_

- Refactor LanguageSwitcher in Navbar to exclude current locale from dropdown options _(2024-12-12)_


### 🔄 Replacements

- Replace default collection description with placeholder text _(2025-02-24)_

- Replace Link with LinkWithParams for author and institution links _(2025-02-17)_

- Replace DialogModal with FullScreenModal and add GenericHeader in EvidenceLibrary _(2025-01-31)_

- Replaced occurences of facetDistribution.collections to collectionsAncestry _(2025-01-14)_


### 🔄 Updates

- Update .gitignore to exclude sitemap.xml _(2025-03-10)_

- Update country filter and country label translations across localization files _(2025-03-05)_

- Update item table schema with APC-related fields and language reference _(2025-03-04)_

- Update sort options to use datePublished instead of dateAdded _(2025-02-27)_

- Update searchIndex cache key to include extraProperties _(2025-02-26)_

- Update resource creation to handle multiple PDFs for an item _(2025-02-19)_

- Update CreateCollectionModal with medium size DialogModal _(2025-01-31)_

- Update CollectionHierarchy opacity classes for dark mode _(2025-01-29)_

- Update package dependencies to include @citation-js/plugin-csl version 0.7.14 in package.json and package-lock.json _(2025-01-17)_

- Update export format in metadata generation to use 'application/x-research-info-systems' for RIS exports

- Changed the MIME type for RIS export from 'application/json' to 'application/x-research-info-systems' in the generateMetadata function.
- This update aligns the export format with standard practices for research information systems, improving compatibility with external tools. _(2025-01-16)_

- Updated logos and added new logos _(2025-01-16)_

- Update middleware and routing to include Swahili and Portuguese locales. Enhanced routing configuration by adding 'sw' and 'pt' to the supported locales, ensuring better internationalization support. _(2025-01-15)_

- Updated translations _(2025-01-15)_

- Update config.json to rename 'items' collection to 'itemsOpenDeved' and restructure collections for improved organization. This change enhances clarity and aligns with the new program focus, ensuring better management of collection items. _(2025-01-13)_

- Update internationalization support by adding en-US and en-GB locales, modifying middleware matcher for new locale formats, and enhancing routing configuration. This commit introduces new JSON files for en-US and en-GB, updates existing locale definitions, and sets 'en-US' as the default locale for improved localization. _(2025-01-13)_

- Update package dependencies to include @citation-js/core, @citation-js/plugin-bibtex, and @citation-js/plugin-ris with their latest versions. This enhances citation management capabilities within the application. _(2025-01-10)_

- Update Next.js configuration to include additional remote image hostname

This commit modifies the Next.js configuration by adding a new remote image hostname for Supabase, enhancing the application's ability to serve images from multiple sources. The inclusion of the 'os' module is also introduced, potentially for future use in hostname-related functionalities. _(2025-01-07)_

- Update package dependencies to include citation-js v0.7.16 _(2025-01-06)_

- Update itemToUserCollection schema to reference 'users' instead of 'user' for improved clarity and consistency in user identification _(2025-01-03)_

- Update next.config.mjs to allow images from additional remote source _(2024-12-31)_

- Update package dependencies to include zod-validation-error for enhanced validation capabilities _(2024-12-30)_

- Update dependencies in package.json and package-lock.json

- Added `bcrypt` version 5.1.1 for password hashing functionality.
- Included `@types/bcrypt` for TypeScript type definitions.
- Added `zod` version 3.24.1 for schema validation.
- Updated package-lock.json to reflect the changes in dependencies and their versions. _(2024-12-30)_

- Update .gitignore to include drizzle configuration _(2024-12-27)_

- Update package dependencies and add @auth/drizzle-adapter

- Added @auth/drizzle-adapter version 1.7.4 to package.json and package-lock.json.
- Updated swr from version 2.2.5 to 2.3.0 in both package files.
- Introduced new dependencies for @auth/core and related modules in package-lock.json. _(2024-12-27)_

- Update package dependencies to include next-auth and related modules. Added new dependencies for improved authentication support, including cookie, jose, oauth, and openid-client. This update enhances the application's authentication capabilities and ensures compatibility with the latest versions of these libraries. _(2024-12-26)_

- Update regex in createRehypeWrapperForTag function to allow optional parentheses around tag syntax. This change enhances flexibility in markdown parsing, improving the handling of various tag formats. _(2024-12-16)_

- Updated translations _(2024-12-13)_

- Updated translations _(2024-12-11)_

- Updated translation files _(2024-12-11)_

- Updated env example _(2024-12-09)_


### 🔗 Integrations

- Integrate user follow and collection schemas into the database schema, enhancing relationships management. Added userToFollow, userCollection, and itemToUserCollection tables and their respective relations. _(2025-01-02)_


### 🔧 Adjustments

- Adjust Logo styling and positioning in LoginModal _(2025-03-04)_

- Adjust base font size to 100% for improved readability _(2025-01-30)_


### 🛠️ Implementations

- Implement dynamic sitemap generation with pagination support _(2025-03-10)_

- Implement country filter chip with flag display in ResourcesView _(2025-03-05)_

- Implement global database connection to prevent client connection issues in production _(2025-02-24)_

- Implement author and institution filters in search index and download items _(2025-02-14)_

- Implement metadata generation in page.tsx with pagination support

- Added `generateMetadata` function to construct metadata based on item retrieval and pagination.
- Integrated `getItems` function to fetch items and handle query parameters.
- Constructed previous and next page URLs for improved navigation.
- Enhanced metadata structure to include Atom feed URL and icon management based on pagination state. _(2025-01-19)_

- Implement rate limiting in middleware for API requests

- Introduced a rate limiting mechanism to control the number of requests per user/IP, enhancing API stability and preventing abuse.
- Added functions to generate rate limit objects and set appropriate headers in responses, including rate limit status and retry information.
- Updated middleware logic to enforce rate limits on specific API routes, returning appropriate error messages for unauthorized access and rate limit exceedance.
- Enhanced logging of rate limit data for better monitoring and debugging. _(2025-01-17)_

- Implement middleware for export format validation and URL rewriting

Added a custom middleware function to handle export requests for 'ris' and 'bibtex' formats. The middleware checks if the requested format is supported and rewrites the URL to the appropriate API endpoint if valid. Updated matcher configurations to accommodate the new export URL structure. _(2025-01-16)_

- Implement Collections feature in items.tsx with feature flag support. Refactor collectionsData to utilize new Collections function for rendering collections, enhancing code organization and readability. Clean up unused code related to collections rendering. _(2025-01-16)_

- Implement caching for user collections and likes in API

This update introduces caching mechanisms for user collections and likes within the API. New functions `getCachedUserCollectionKeys` and `getCachedUserLikes` are added to fetch and cache user-specific data, improving performance by reducing database queries. The caching logic ensures that data is retrieved efficiently, with options to ignore the cache when necessary. Additionally, the `updateCachedUserCollectionKeys` function is introduced to refresh the cache for user collections. Overall, these changes enhance data retrieval efficiency and user experience. _(2025-01-03)_

- Implement conditional static page generation based on environment variable. The generateStaticParams function now checks if SHOULD_GENERATE_STATIC_PAGES is set to "true" before fetching items from the database. If the variable is not set, it returns an empty array, enhancing control over static page generation. _(2024-12-23)_

- Implement conditional sitemap generation based on environment variable. The generateSitemaps function now checks if SHOULD_GENERATE_SITEMAP is set to "true" before fetching items and generating sitemaps. If the variable is not set, it returns an empty array, improving control over sitemap generation. _(2024-12-23)_

- Implement PostHog client for analytics tracking. This new file initializes the PostHog client with environment variables for the API key and host, enabling event tracking and feature flag management in the application. _(2024-12-17)_


### 🤖 AI Features

- Update main1.yml _(2025-03-08)_

- Create main1.yml _(2025-03-08)_

- Update main.yml _(2025-03-08)_

- Create main.yml _(2025-03-08)_

- Remove debug console log in AI chat route _(2025-03-08)_

- Update AI chat system prompt with refined research assistant description _(2025-03-05)_

- Implement environment flag to disable embeddings in AI search route _(2025-03-05)_

- Add environment flag to disable embeddings in AI search _(2025-03-05)_

- Add Jacob Foundation Domains section to config _(2025-03-05)_

- Add localization for smart screening and field management translations _(2025-03-04)_

- Handle multi-value institution in metadata and embeddings generation _(2025-03-01)_

- Update OpenAlex and Domains configuration in config.json _(2025-03-01)_

- Add flagcdn.com to Next.js image domains _(2025-03-01)_

- Handle multiple institutions in AI allowance check _(2025-03-01)_

- Enhance AI Chat UI with Tooltips and Compact Buttons _(2025-02-27)_

- Update Gemini model version to latest lite version _(2025-02-27)_

- Enhance AI chat route with improved tool configuration and expanded system prompt _(2025-02-26)_

- Increase similarity search result limit from 100 to 200 in findRelevantContent _(2025-02-26)_

- Add utility function to clean AI response links _(2025-02-26)_

- Add max duration export for chat modal processing _(2025-02-26)_

- Refactor item cleaning for AI chat with dedicated utility function _(2025-02-26)_

- Add Smart Screening modal to EvidenceLibrary with dynamic field configuration _(2025-02-26)_

- Add smart screening functionality to ChatModal with dynamic resource screening _(2025-02-26)_

- Add pricing for Gemini 2.0 Flash AI model _(2025-02-26)_

- Implement AI-powered smart screening for research items _(2025-02-26)_

- Lower similarity threshold for more inclusive AI content search _(2025-02-26)_

- Enhance AI chat search with dynamic result processing and improved data handling _(2025-02-26)_

- Enhance AI chat route with advanced search and system prompt refinement _(2025-02-24)_

- Add detailed logging and progress tracking for PDF embeddings generation _(2025-02-24)_

- Optimize AI chat route with reduced search limit and added max duration _(2025-02-19)_

- Modify AI chat system prompt to be more generalized and flexible _(2025-02-19)_

- Refactor EvidenceLibrary to conditionally render AI chat with feature flag _(2025-02-19)_

- Update OpenAI embedding model to text-embedding-3-small _(2025-02-19)_

- Enhance AI chat route with research-oriented system prompt and database search tool _(2025-02-19)_

- Modify ChatModal response detection to check only for assistant role _(2025-02-19)_

- Update createResource and findRelevantContent to support parent-child item relationships in embeddings _(2025-02-19)_

- Add custom transition timing function and accent glow shadow in Tailwind config _(2025-02-18)_

- Add parentKey and itemKeyIndex to embeddings table schema _(2025-02-18)_

- Add clickable links for authors and institutions in item details _(2025-02-14)_

- Add translation tool script for automated localization using Gemini AI _(2025-02-10)_

- Add detailed metadata translations across language files _(2025-02-10)_

- Update AI chat route to localize tool call information message _(2025-02-07)_

- Add AI route for generating questions from PDF content _(2025-02-07)_

- Add spring transition timing function to Tailwind config _(2025-02-07)_

- Reorder AI models and providers list _(2025-02-06)_

- Refactor ChatModal with improved UI and interaction handling _(2025-02-06)_

- Refine shared rules and chat prompt configuration for AI interactions _(2025-02-06)_

- Add className prop support to DialogModal with tailwind-merge _(2025-02-06)_

- Add structure rules to AI route for PDF-based interactions _(2025-02-06)_

- Refine AI chat route prompt and tool description for more proactive information retrieval _(2025-02-06)_

- Deduplicate tool invocations in chat modal rendering _(2025-02-06)_

- Update AI SDK dependencies and improve chat modal rendering _(2025-02-05)_

- Reorder AI providers and models list _(2025-02-05)_

- Include page information in embedding similarity search results _(2025-02-05)_

- Remove unused proofreader prompt from AI route configuration _(2025-02-05)_

- Add tool-based PDF content retrieval and enhance chat UI with tool invocation display _(2025-02-05)_

- Simplify chat assistant configuration prompts _(2025-02-05)_

- Implement embedding generation and similarity search for PDF content _(2025-02-05)_

- Add embeddings table schema for vector search _(2025-02-05)_

- Update config rules for PDF and chat assistant behavior _(2025-02-05)_

- Refactor AI models configuration and improve model icon rendering _(2025-02-04)_

- Add max-width breakpoints to Tailwind configuration _(2025-01-31)_

- Replaced occurences of AIModal with respective FullScreenModal or DialogModal _(2025-01-30)_

- Adjust last update text opacity in ResourcesView

- Updated text opacity for the last update timestamp
- Increased opacity from 40% to 60% for improved readability
- Maintained consistent styling for light and dark modes _(2025-01-29)_

- Add revalidation caching for main attributes and search index

- Added 60-second revalidation for getMainAttributes() and searchIndex() functions
- Improved data freshness and performance by implementing cache revalidation
- Maintained existing caching strategy with added time-based refresh mechanism _(2025-01-27)_

- Add collection-related translations across multiple languages

- Introduced new translation keys for collection management in Arabic, Chinese, German, English (GB/US), French, Hindi, and Swahili
- Added keys for collection description, name, visibility, and accessibility options
- Maintained consistent translation structure across different language files _(2025-01-27)_

- Update eKitabu logo image

- Replaced eKitabu logo image in the public/institutions directory
- Maintained existing file path _(2025-01-27)_

- Update Ekitabu logo images

- Replaced light and dark logo images for Ekitabu
- Maintained existing file paths in the public/logos/ekitabu directory _(2025-01-27)_

- Refactor collection and user relations to include relation names

- Updated the collection relations to specify relation names for parent-child relationships, enhancing clarity in the data model.
- Modified user relations to include relation names for following and followers, improving the readability and maintainability of the user relationship structure.
- Ensured consistency in relation naming across the schema for better understanding of relationships.

These changes aim to improve the clarity and organization of the database schema, facilitating easier navigation and understanding of relationships. _(2025-01-23)_

- Refactor authentication flow to integrate user authorization

- Introduced the `authorize` function to streamline user authentication, enhancing error handling for invalid credentials.
- Updated the `authenticate` function to utilize the new authorization logic, improving the overall security and efficiency of the authentication process.
- Simplified the return structure for error handling, providing clearer feedback for invalid login attempts.

These changes aim to enhance the user experience by ensuring a more robust and secure authentication mechanism. _(2025-01-23)_

- Refactor authentication logic and enhance error handling

- Updated the authentication configuration to include new actions for user authorization and retrieval.
- Improved the credentials schema validation with custom error messages for email and password.
- Simplified the authorization process by integrating the new `authorize` function, enhancing error handling for invalid credentials and user registration.
- Removed redundant user retrieval and creation functions, streamlining the authentication flow.

These changes aim to enhance the security and efficiency of the user authentication process. _(2025-01-23)_

- Implement user authentication and registration logic

- Added functions for user retrieval and creation, utilizing bcrypt for password hashing.
- Integrated Zod for schema validation of credentials during the authorization process.
- Enhanced the authorization function to handle user registration and login, including error handling for existing users and invalid credentials.

These changes aim to improve the user experience by providing a secure and efficient authentication flow. _(2025-01-23)_

- Enhance user likes and item retrieval logic in API

- Added revalidation for user profile path after fetching likes to ensure up-to-date data.
- Updated item retrieval logic to utilize the new `getItems` function, streamlining the process and improving performance.
- Removed redundant checks in the item retrieval process, enhancing code clarity and efficiency.

These changes aim to optimize the user experience by ensuring accurate and timely data representation in user profiles and item listings. _(2025-01-22)_

- Refactor and enhance item retrieval and filtering logic in actions.ts

- Improved the `getItems` function by adding a `userId` parameter to facilitate user-specific filtering.
- Enhanced the handling of collections and user filters, ensuring that user preferences are accurately reflected in search results.
- Refactored the `getProfileSearchFilter` function for better clarity and efficiency, including improved handling of likes and collections.
- Streamlined the `searchIndex` function to utilize caching more effectively and ensure that item data is processed and cached correctly.

These changes aim to optimize item retrieval processes and improve the overall user experience by providing more relevant search results based on user-specific data. _(2025-01-22)_

- Enhance user likes caching logic in API

- Updated the caching logic in `getCachedUserLikes` to include a check for deleted likes, ensuring only active likes are retrieved from the database.
- This change improves data integrity by preventing deleted likes from being cached and returned, enhancing the overall user experience.

These changes aim to optimize the user likes retrieval process and maintain accurate data representation. _(2025-01-22)_

- Add DeepSeek AI model integration and update providers list _(2025-01-22)_

- Update package.json and package-lock.json to include @ai-sdk/deepseek dependency

- Added `@ai-sdk/deepseek` version `0.1.0` to both `package.json` and `package-lock.json` to enhance AI capabilities.
- Updated the package-lock to reflect the new dependency structure and ensure proper installation.

These changes aim to integrate the latest AI SDK for improved functionality within the application. _(2025-01-22)_

- Refactor rate limiting logic and enhance middleware functionality

- Introduced a new utility function `unescapeXML` for XML handling.
- Improved rate limiting by comparing distinct ID and IP-based limits, ensuring the stricter limit is applied.
- Updated middleware to handle additional routes for profile-specific atom feeds.
- Enhanced URL redirection logic for root path and feed exports, improving navigation and API integration.

These changes aim to optimize rate limiting and expand the middleware's capabilities for better request handling. _(2025-01-22)_

- Added AI usage restrictions based on the current item _(2025-01-22)_

- Update package.json and package-lock.json to include @ai-sdk/mistral dependency

- Added `@ai-sdk/mistral` version `1.1.0` to both `package.json` and `package-lock.json` to enhance AI capabilities.
- Updated the package-lock to reflect the new dependency structure and ensure proper installation.

These changes aim to integrate the latest AI SDK for improved functionality within the application. _(2025-01-22)_

- Update package.json to include new dependencies for analytics and authentication

- Added `@vercel/analytics`, `next-auth`, and `next-intl` packages to enhance analytics capabilities and support authentication features.
- Updated the package structure to ensure compatibility with the latest Next.js version.

These changes aim to improve application functionality by integrating essential tools for analytics and user authentication. _(2025-01-21)_

- Enhance item search functionality with collections data retrieval

- Updated the `searchIndex` function to concurrently fetch search results and user collections using `Promise.all`.
- Integrated collections data into the item processing logic, allowing items to include associated collections information.
- Improved import structure by adding `getCachedCollections` to streamline data retrieval.

These changes aim to enrich the item search experience by providing additional context through collections data, enhancing user interaction and data presentation. _(2025-01-20)_

- Enhance CacheProvider with local storage for last fetched data

- Added `lastFetchedData` state and `setLastFetchedData` function to CacheProvider, utilizing local storage for persistent data management.
- Implemented `useLastFetchedData` hook to manage and update last fetched items, ensuring unique item storage and limiting the total to 100.
- Updated context provider to include new state variables for improved data handling and caching efficiency.

These changes aim to optimize data retrieval and enhance the caching mechanism within the application. _(2025-01-20)_

- Refactor caching logic in API to use global cache structure

- Replaced individual cached item and collection variables with a unified global cache structure for improved data management.
- Updated caching functions to utilize `global.cacheUser` for storing and retrieving cached items, collections, user likes, and status.
- Enhanced performance by reducing redundant cache checks and ensuring consistent data retrieval across API calls.

These changes aim to streamline the caching mechanism, improve performance, and enhance memory management within the application. _(2025-01-20)_

- Enhance caching mechanism and add global cache variables

- Updated ESLint configuration to disable the "no-var" rule.
- Introduced global variables for caching configurations and user data using NodeCache in a new global.d.ts file.
- Implemented a register function in instrumentation.ts to initialize NodeCache instances based on the runtime environment.

These changes aim to improve caching capabilities and type safety within the application. _(2025-01-20)_

- Update package.json and package-lock.json to include node-cache dependency

- Added "node-cache" version 5.1.2 to both package.json and package-lock.json for improved caching capabilities.
- Introduced "clone" as a dependency of "node-cache" to ensure compatibility and functionality.

These changes aim to enhance the application's caching mechanisms, improving performance and resource management. _(2025-01-20)_

- Update dependencies in package.json and package-lock.json to Next.js 15.1.5 and React 19.0.0

- Upgraded Next.js from 15.1.4 to 15.1.5 for improved performance and security.
- Updated React and React DOM to use version 19.0.0 with caret (^) to allow for future minor updates.
- Adjusted related dependencies in package-lock.json to reflect the new versions.

These changes aim to ensure the application is using the latest stable versions of critical libraries, enhancing overall functionality and security. _(2025-01-19)_

- Refactor item retrieval and enhance PDF handling in API

- Updated item retrieval logic to utilize `getCachedItemSmall` for improved performance and memory management.
- Introduced `fullTextPDFs` property in the Item type definition to support additional PDF data handling.
- Enhanced metadata generation to correctly reference full text PDFs in item attachments.
- Refactored API routes to cleanly extract and assign full text PDF data to attachments, ensuring accurate data representation.

These changes aim to optimize data handling and improve the overall efficiency of item-related API responses. _(2025-01-19)_

- Enhance actions.ts with improved caching and type safety

- Added new imports for `InferSelectModel` and caching functions `cachedItemsSmall` and `setCachedItemSmall` to optimize data handling.
- Updated type annotations for better type safety in the `getProfileSearchFilter` function, ensuring correct handling of user likes.
- Refined the filtering logic in `getMainAttributes` to exclude attributes ending with "fullTextPDFs".
- Implemented caching for search index results to improve performance and reduce redundant data fetching.

These changes aim to enhance the efficiency and reliability of data retrieval processes in the application. _(2025-01-19)_

- Refactor caching mechanism in API to utilize global variables

- Introduced global variables for caching items, user collection keys, user likes, status, and collections to improve data persistence across requests.
- Added new functions `getCachedItemSmall` and `setCachedItemSmall` for handling smaller cached items, enhancing the caching strategy.
- Updated existing cached item retrieval logic to utilize the new global caching approach, ensuring better performance and memory management.

These changes aim to streamline the caching process and improve the efficiency of data retrieval in the application. _(2025-01-19)_

- Refactor API routes to improve performance and code clarity

- Removed unnecessary console logs from cache and collections routes.
- Updated item retrieval logic to use `collectionsAncestry` instead of `collections` for better data handling.
- Simplified GET request handling in items route by utilizing `getItems` and `defaultParams` for cleaner query parameter management.
- Enhanced user items route to streamline search filter application and improve URL handling.

These changes aim to optimize API responses and enhance maintainability across the application. _(2025-01-19)_

- Refactor export response handling in route.ts to include proper content type and disposition

- Updated the GET function to return a Response object with dynamic headers based on the requested format (RIS or BibTeX).
- Set the Content-Disposition header to prompt file download with a filename that reflects the item key and format.
- Improved response structure for better compatibility with client-side handling of exported item data. _(2025-01-19)_

- Implement caching and enhance search functionality in actions.ts

- Introduced unstable_cache for improved performance in getMainAttributes and searchIndex functions, optimizing data retrieval.
- Refactored searchIndex to accept searchParams directly, enhancing flexibility in query handling.
- Added getItems function to streamline item retrieval based on search parameters, improving code organization and usability.
- Enhanced filtering logic in searchIndex to utilize cached results, improving efficiency in search operations. _(2025-01-19)_

- Refactor sitemap generation logic for improved readability and structure

- Enhanced the getItems function with better formatting and consistent return structure.
- Updated the generateSitemaps function to utilize modern JavaScript features for clarity.
- Improved the sitemap function to include alternate language URLs, enhancing multilingual support.
- Ensured consistent use of semicolons and formatting across the file for better code maintainability. _(2025-01-19)_

- Update Next.js configuration to enhance image handling and introduce stale time settings

- Added stale time configuration for dynamic content to improve caching behavior.
- Reformatted image remote patterns for consistency and clarity.
- Maintained existing rewrites for API endpoints without functional changes, ensuring continued support for external resources. _(2025-01-19)_

- Refactor valueFormatter in items.tsx to simplify filtering logic

- Streamlined the filtering process for extra values by removing unnecessary complexity in the valueFormatter function.
- Enhanced code readability and maintainability by directly converting values to an array without additional filtering conditions, improving performance in processing citation data. _(2025-01-17)_

- Enhance item conversion functionality to support additional citation formats

- Added support for "citation" format in the convertItem function, allowing for more versatile item export options.
- Refactored the conversion logic to accumulate results in an array instead of a single string, improving readability and maintainability.
- Updated error handling to log conversion errors for better debugging. _(2025-01-17)_

- Enhance BibTeX export functionality and improve code structure

- Added support for CSL plugin to enhance citation formatting capabilities.
- Refactored Zotero to BibTeX type mapping to use camelCase for consistency.
- Improved field mapping and handling of various item types, including better handling of creators and publication details.
- Enhanced HTML markup conversion to TeX, ensuring accurate representation of rich text.
- Streamlined the formatting process for better readability and maintainability.
- Updated the mapping table to include additional characters and symbols for improved output accuracy. _(2025-01-17)_

- Refactor links structure and update icon references in links.ts

- Introduced a new NAVBAR_ICONS constant to centralize icon management.
- Updated the links object to reference icons by key instead of directly, enhancing maintainability.
- Reorganized the links into 'small' and 'wide' categories for better clarity and usage.
- Ensured all icon references in the links are consistent with the new structure. _(2025-01-16)_

- Implement metadata generation for item pages in page.tsx. Added a new function to retrieve current item data and generate structured metadata, including citation details and other relevant information. This enhances SEO and improves the overall data handling for item pages. _(2025-01-16)_

- Update middleware matcher to exclude additional path '/ingest' for improved routing accuracy. This change enhances the middleware's path matching logic, ensuring better handling of user requests while maintaining existing functionality for locale-prefixed user routes. _(2025-01-16)_

- Refactor BibTeXExporter to improve attachment handling. Removed unnecessary console log and streamlined attachment string construction by ensuring file data is only exported when specified in options. This enhances code clarity and maintains functionality. _(2025-01-15)_

- Refactor valueFormatter to streamline rendering. Removed unnecessary wrapper elements and improved the display of extra values. This change enhances code clarity and maintains the overall presentation of items. _(2025-01-14)_

- Add BibTeX export functionality with comprehensive mapping and formatting

This commit introduces a new BibTeXExporter class in the formatAsBibTeX.ts file, enabling the conversion of Zotero items to BibTeX format. The implementation includes detailed mappings for various item types and fields, ensuring accurate representation of bibliographic data. Additionally, it incorporates HTML markup handling and character escaping for proper LaTeX formatting. This enhancement significantly improves citation management capabilities within the application, aligning with the recent updates to citation-js modules. _(2025-01-10)_

- Refactor actions.ts to remove unused imports and streamline code structure

This commit cleans up the actions.ts file by removing unnecessary imports, including signIn from next-auth/react, Error from next/error, and ItemsGetResponse from app/api/items/types. This refactoring improves code clarity and maintainability by eliminating clutter and focusing on essential dependencies. _(2025-01-08)_

- Enhance getCachedItem function to support cache bypass

This commit updates the getCachedItem function in cache.ts to include an optional 'ignoreCache' parameter. When set to true, this parameter allows the function to bypass the cache and fetch the item directly, improving flexibility in item retrieval. This change enhances the functionality of the caching mechanism while maintaining existing behavior when the parameter is not used. _(2025-01-07)_

- Refactor valueFormatter to simplify citation rendering

This commit updates the valueFormatter function in items.tsx to directly use the citation value in the CopyButton, removing the previous APA formatting logic. This change enhances code clarity and maintains the functionality of the CopyButton for easy citation copying. _(2025-01-07)_

- Refactor citation rendering in valueFormatter to directly use citation value

This commit simplifies the citation rendering logic in the valueFormatter by directly using the citation value instead of formatting it to HTML with the APA template. This change enhances the clarity of the code and maintains the functionality of the CopyButton for easy citation copying. _(2025-01-07)_

- Add @tailwindcss/container-queries plugin to Tailwind CSS configuration _(2025-01-06)_

- Update package dependencies to include @tailwindcss/container-queries v0.1.1 _(2025-01-06)_

- Enhance NextAuth configuration by adding itemsCollections structure for improved user session management

This commit introduces a new itemsCollections property to the NextAuth user session configuration, allowing for a more organized representation of user-specific collections and their associated timestamps. This change enhances the type safety and maintainability of the authentication module, facilitating better management of user data within the application. _(2025-01-06)_

- Refactor cachedUserLikes structure to use InferSelectModel for improved type safety

This commit updates the cachedUserLikes map to utilize InferSelectModel from the usersToLikes schema, enhancing type safety and consistency in the data structure. The retrieval of user likes has been streamlined by removing unnecessary column specifications, simplifying the query process. These changes contribute to better maintainability and clarity in the caching mechanism for user likes. _(2025-01-06)_

- Enhance itemToUserCollection schema with userId and deleted fields

This update modifies the itemToUserCollection schema by adding a userId field for referencing the user and a deleted field to indicate the item's deletion status. The primary key constraint has been updated to include userId, ensuring data integrity and better management of user-item relationships. _(2025-01-03)_

- Refactor session management in NextAuth configuration to utilize getProfile function

- Replaced inline likes retrieval with a call to getProfile, streamlining user session updates.
- Enhanced session.user object with updated user profile information, improving maintainability and readability of the authentication flow. _(2024-12-31)_

- Refactor authentication flow in NextAuth configuration

- Improved user registration and login handling by refining the credentials provider logic.
- Enhanced error handling during credential validation using zod-validation-error for clearer feedback.
- Streamlined user creation process and ensured proper password hashing with bcrypt.
- Updated session management to ensure robust handling of user sessions and tokens.
- Enhanced code readability and maintainability through consistent formatting and structure. _(2024-12-30)_

- Add API routes for user likes management

- Implemented GET and POST endpoints in `src/app/api/like/route.ts` for fetching and managing user likes.
- Added session validation to ensure only authenticated users can access the endpoints.
- The GET endpoint retrieves a user's likes from the database.
- The POST endpoint allows users to like or unlike items, handling both creation and deletion of likes.
- Enhanced error handling for better response management in case of failures. _(2024-12-27)_

- Refactor NextAuth integration to use centralized configuration

- Replaced inline Google provider configuration with a reference to a new authOptions file.
- Streamlined the NextAuth handler setup for improved maintainability. _(2024-12-27)_

- Enhance GenerativeModal with AIControls for improved content management and export options. Added dropdown functionality for copying and exporting content in various formats (Markdown, HTML, plain text). Introduced content reference for better handling of displayed content. This update streamlines user interactions and enhances overall functionality. _(2024-12-23)_

- Update .env.example to add new environment variables for Vercel, Google, and Anthropic integrations. This change enhances configuration options for the application by including keys for sitemap generation, static page generation, and generative AI models. _(2024-12-23)_

- Add useAIFeature hook for AI interaction management _(2024-12-20)_

- Refactor type definitions in Item, links, and routing files. Moved AIHistory and LinkObject type definitions to their respective type files for better organization and maintainability. Cleaned up unused code in routing.ts to streamline internationalization support. _(2024-12-20)_

- Add AIHistory type definition to improve AI data management _(2024-12-20)_

- Remove temperature setting from POST request in chat route to streamline AI response handling. This change enhances the functionality by allowing for default temperature management, improving overall user experience. _(2024-12-19)_

- Update package dependencies: remove 'cookie-cutter' and add 'sharp' (v0.33.5) along with 'detect-libc' (v2.0.3) for improved image processing capabilities. This change enhances the project's functionality and maintains compatibility with the latest Node.js versions. _(2024-12-19)_

- Enhance useAIStream hook by adding setCompletion function to improve response handling. This update allows for better control over the completion state, enhancing the overall functionality and maintainability of the hook. _(2024-12-19)_

- Refactor AI module to include usage tracking and pricing calculations. Added trackUsage function for analytics integration with PostHog, utilizing model pricing data for cost estimation. Improved code readability by consolidating imports and ensuring consistent formatting. _(2024-12-17)_

- Add limit parameter to AI embeddings route for response control _(2024-12-17)_

- Enhance chat route by integrating distinctId for user tracking and implementing usage tracking on stream completion. _(2024-12-17)_

- Enhance AI route functionality by integrating distinctId for user tracking and adding usage tracking on stream completion. Removed commented-out code for clarity and improved response handling. This update aligns with ongoing efforts to enhance analytics capabilities within the application. _(2024-12-17)_

- Integrate PostHog distinctId into ChatModal request body for enhanced user tracking. This update allows for better identification of users in analytics, improving event tracking capabilities within the application. _(2024-12-17)_

- Integrate PostHog analytics tracking into useAIStream hook. Added distinctId to request body for user identification, enhancing event tracking capabilities in the application. _(2024-12-17)_

- Add pricing constants for AI models in ai.ts _(2024-12-17)_

- Add maxDuration constant to AI route for response time control _(2024-12-16)_

- Set default temperature for AI responses in chat route. This change ensures consistent response variability by initializing the temperature parameter to 0, enhancing predictability in AI-generated outputs. _(2024-12-16)_

- Refactor ChatModal to improve message handling and error management. Added error handling in the useChat hook, allowing for appending error messages. Enhanced message appending functionality and updated message display logic to include error message styling. This change streamlines user interaction and improves overall chat experience. _(2024-12-16)_

- Enhance useAIStream hook to include error handling in response. Updated return object to provide error information alongside completion and stream functions, improving error management in AI interactions. _(2024-12-16)_

- Refactor AI routes to replace 'shared_critical_rules' with 'shared_rules' and 'pdf_rules' in configuration. Updated logic to conditionally include PDF rules based on attachment availability. This change enhances clarity and maintains consistency across AI functionalities. _(2024-12-16)_

- Shared prompts now being used _(2024-12-13)_

- Changed prompts, added shared array _(2024-12-13)_

- Changed embeddings endpoint description _(2024-12-13)_

- ChatModal now supports multi models _(2024-12-13)_

- AIModal replaced with GenerativeModal _(2024-12-13)_

- Added virtualization to autocomplete listbox for potential performance gains _(2024-12-13)_

- Chat endpoint now supports multi models _(2024-12-13)_

- Ai endpoint now supports multi models _(2024-12-13)_

- Embeddings search frontend _(2024-12-13)_

- New ai.ts lib file with providers array and model/provider combo extraction by index function _(2024-12-13)_

- Added ChatGPT, Claude and Gemini icons _(2024-12-13)_

- Added new embeddings endpoint _(2024-12-13)_

- Updated useAIStream to use AI SDK functions _(2024-12-12)_

- ChatModal now uses AI SDK functions _(2024-12-12)_

- Updated prompts _(2024-12-12)_

- AI Chat endpoitn now uses AI SDK _(2024-12-12)_

- AI generation endpoint now uses AI SDK _(2024-12-12)_

- Vercel AI SDK setup _(2024-12-12)_

- Enhance useAIStream hook with locale support for AI responses

- Added locale detection using next-intl to customize AI response headers.
- Updated fetch request to include "Content-Type" and "Accept-Language" headers based on the detected locale.
- Modified dependencies in the stream function to include locale for improved response handling. _(2024-12-12)_

- AIModal and ChatModal localization _(2024-12-12)_

- Add AI interaction features and localization support in message files

- Introduced new AI-related keys in English, Arabic, and German JSON message files for summarization and explanation functionalities. _(2024-12-12)_

- Enhance AI response handling with locale support and prompt updates

- Added locale detection from request headers to customize AI responses based on language preferences.
- Updated system prompts in config to enforce language-specific responses, ensuring clarity and relevance in explanations and summaries.
- Modified the AI response structure to include the detected locale, improving user experience across different languages. _(2024-12-12)_

- Changed the prompt slightly _(2024-12-06)_

- Updated AI assistant prompts in config.json to enforce mandatory markdown formatting for responses in both explain and summarize functions, enhancing clarity and consistency in output. _(2024-12-06)_

- Exported the prompts to the config json, made so that both summarize and explain endpoints are in the same file _(2024-12-05)_

- Openai package _(2024-12-05)_

- Added ai summaries, explanations and chat _(2024-12-05)_


### 🧪 Testing

- Testing to see if disabling the optional generatidStaticParams fixed the internal server error _(2024-12-27)_

<!-- generated by git-cliff -->
