## 1. Introduction

### 1.1 Purpose
The purpose of this document is to define the requirements for the Semantic Web-Based Social Media Analysis (SWE-599) project. The system will analyze Reddit data to identify relationships between entities, analyze sentiment, track trends, and provide location-based inferences.

### 1.2 Scope
The system will allow users to analyze data by specifying:

* Entities of interest (e.g., people, events, locations)
* Context (e.g., politics, sports)
* Timeframes for analysis

The system will produce visualizations and insights to assist users in understanding trends, relationships, and sentiment. Use cases include social media trend analysis, insights, and geographic sentiment mapping.

### 1.3 Definitions and Acronyms
* **API (Application Programming Interface):** A set of functions and protocols that allow different software applications to communicate with each other. In this project, the Reddit API is used to fetch data.
* **Context:** The thematic or topical focus within which entities and relationships are analyzed (e.g., Politics, Science, Sports).
* **Data Processor:** A system component that analyzes raw data fetched from Reddit, extracting entities, relationships, and trends.
* **Dataset:** A collection of structured data, such as Reddit posts and comments, used for analysis.
* **Entity:** A named item in the text, such as a person, place, or organization, identified through Named Entity Recognition (NER).
* **Entity Co-occurrence:** The frequency of two or more entities being mentioned together within the same context or text segment.
* **Frequency Analysis:** The process of analyzing how often specific entities or combinations of entities occur over time.
* **Geospatial Visualization:** A graphical representation of location-based data on maps, showing patterns or relationships tied to specific geographical areas.
* **Knowledge Base:** A structured database that provides semantic information about entities and their relationships (e.g., Wikidata).
* **Location Entity:** A specific mention of a place or region in the text, such as "New York" or "Europe," which can be extracted or inferred.
* **NEL (Named Entity Linking):** The process of associating recognized entities with their corresponding entries in a knowledge base.
* **NER (Named Entity Recognition):** The identification of entities like names, dates, and locations in text.
* **NLP (Natural Language Processing):** A field of AI that focuses on the interaction between computers and human language, enabling text analysis.
* **OAuth (Open Authorization):** An authorization protocol used for secure API access. It ensures that a client application has the proper permissions to fetch data from an API.
* **Post:** A single submission or entry on Reddit, consisting of text, images, or links.
* **Processing Timeframe:** The time period for which data is fetched and analyzed, defined by the user.
* **RDF (Resource Description Framework):** A framework for representing information in a semantic web format using triples (subject-predicate-object).
* **Reddit API:** An API provided by Reddit for accessing and interacting with its platform's data.
* **Semantic Web:** A web of data with meaning, where information is linked to enable better understanding and automation.
* **Sentiment Analysis:** The classification of text to determine its sentiment polarity (positive, negative, or neutral).
* **Social Media Analysis:** The process of examining data from social media platforms to extract trends, insights, and relationships.
* **Temporal Analysis:** The study of changes in data over time, such as tracking entity frequency or sentiment trends during specific periods.
* **Triple Store:** A database designed for storing and querying RDF triples (subject-predicate-object).
* **User Interface (UI):** The visual front-end of the system that allows users to input parameters and view results.
* **Visualization:** Graphical representations of data, such as charts, graphs, and maps, to provide insights.
* **W3C (World Wide Web Consortium):** An international organization that develops web standards, including those for the Semantic Web.

## 2. System Overview
The system comprises the following major components:

* User Interface: Allows users to specify parameters and view analysis results.
* Data Collector: Interfaces with the Reddit API to fetch posts and comments.
* Data Processor (NLP and Sentiment Analysis Modules): Extracts named entities, analyzes trends, and performs sentiment analysis.
* Data Visualizer (Data Visualization Module): Visualizes the output based on results and user preferences. 

## 3. Functional Requirements
### 3.1. Data Collection
3.1.1 The system shall connect to the Reddit API using secure OAuth2 authentication.

3.1.2 The system shall allow users to specify filters for data collection, including:
* Keywords or entities (e.g., "Donald Trump," "US election")
* Subreddits (e.g., r/politics, r/worldnews)
* Timeframes (start and end dates)

3.1.3 The system shall retrieve posts and comments, including metadata such as:
* User location (if available)
* Post timestamp
* Upvote/downvote count and comment count

3.1.4 The system shall handle Reddit API rate limits by queueing requests when limits are exceeded.
### 3.2. Data Preprocessing
3.2.1 The system shall clean and preprocess raw text data by:
* Removing stop words, URLs, and special characters.
* Normalizing text (e.g., lowercasing, stemming, or lemmatization).

3.2.2 The system shall detect and handle spam or low-quality content based on predefined rules.
### 3.3. Named Entity Recognition (NER)
3.3.1 The system shall use NLP models to identify entities such as persons, locations, organizations, events.

3.3.2 The system shall provide users with a list of detected entities for verification and selection.
### 3.4. Named Entity Linking (NEL)
3.4.1 The system shall link recognized entities to entries in external knowledge bases (e.g., Wikidata).

3.4.2 The system shall resolve ambiguous entities by considering contextual information (e.g., linking "Washington" to a location or a person based on usage).
### 3.5. Sentiment Analysis
3.5.1 The system shall classify sentiment in posts and comments as:
* Positive
* Negative
* Neutral

3.5.2 The system shall aggregate sentiment scores over time to identify trends.
### 3.6. Temporal Analysis
3.6.1 The system shall track entity usage frequency over user-defined time periods.

3.6.2 The system shall identify trends in entity relationships based on:
* Co-occurrence frequency
* Changes in sentiment over time
* Significant events (e.g., elections)
### 3.7. Location-Based Analysis
3.7.1 The system shall extract location information from:
* User-provided data (e.g., Reddit user profiles)
* Contextual location mentions in text (e.g., "New York")

3.7.2 The system shall map location-based sentiment trends using geospatial visualizations.
### 3.8. Visualization
3.8.1 The system shall generate the following types of visualizations:
* Line charts for temporal trends in entity usage or sentiment.
* Heatmaps for geospatial analysis of location-based data.
* Network graphs showing relationships between entities.

3.8.2 The system shall allow users to customize visualizations by selecting:
* Timeframes
* Specific entities
* Data categories (e.g., sentiment, co-occurrence)
### 3.9. User Interface
3.9.1 The system shall provide a web-based interface for users to:
* Enter analysis parameters (e.g., keywords, context, timeframe)
* View and interact with results (e.g., zoom, filter)

3.9.2 The system shall allow users to export results in various formats:
* CSV for raw data
* PDF for visualizations and reports
* JSON for structured data
### 3.10. Notifications and Alerts
3.10.1 The system shall notify users when:
* Data retrieval or processing is complete.
* Rate limits are reached, and requests are queued.

3.10.2 The system shall allow users to set alerts for significant changes in trends or relationships.