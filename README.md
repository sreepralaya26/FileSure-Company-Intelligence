# 🏢 FileShore – Company Intelligence

### 🔍 A Smarter Way to Explore and Discover Indian Company Information

FileShore – Company Intelligence is a web-based company discovery and search platform designed to simplify the process of finding and exploring Indian company records. It brings together an organised directory of **600 company records** and combines intelligent search capabilities, advanced filtering, data exploration, and a user-friendly interface.

The platform helps users discover company information using company names, previous company names, and CIN/LLPIN identifiers. It also provides filtering options, useful search suggestions, and CSV data handling to make company discovery more convenient and efficient.

Built with HTML, CSS, and JavaScript, FileShore focuses on making company information easier to access through a responsive and interactive web experience.

---

## 🌟 Project Highlights

- 📊 **600 Company Records** – An organised collection of Indian company information.
- 🧠 **Intelligent Search** – Search functionality designed to recognise approximate matches and spelling variations.
- 🔎 **Multiple Search Methods** – Search using current names, previous names, and company identification numbers.
- 🎯 **Advanced Filtering** – Narrow results using state, company status, and entity type.
- 📥 **CSV Data Management** – Import and download company records.
- 💡 **Helpful Search Experience** – Suggestions and meaningful messages when no matching records are found.
- 📱 **Responsive Interface** – A modern, colourful interface with pagination and responsive layouts.

---

## 🚀 Core Features – Seven Key Capabilities

### 1. 🧠 Smart Search with Spelling Error Detection

Finding a company should not require remembering its exact spelling. FileShore includes an intelligent search mechanism designed to identify relevant company records even when users enter slightly incorrect spellings or incomplete names.

**What it offers:**
- Recognises approximate company-name matches.
- Helps identify results despite minor spelling mistakes.
- Supports partial-name searches.
- Reduces the need for exact keyword matching.
- Makes company discovery more convenient.

**Example:** A user searching for a company with a minor spelling variation can still discover relevant matching records.

### 2. 🕘 Previous Company Name Search

Companies may change their registered names over time. Searching only by the current company name can make it difficult to locate records using older names.

FileShore supports searches using previously registered company names, helping users identify companies even when their names have changed.

**What it offers:**
- Searches available previous company names.
- Helps connect older names with current company records.
- Makes historical name-based discovery easier.
- Provides another way to identify a company.

**Example:** If a company has changed its name, users can search using its former name to locate the corresponding record.

### 3. 🆔 CIN / LLPIN-Based Search

Company identification numbers provide another way to locate business records. FileShore supports searching through identification numbers, reducing dependence on company-name searches.

**What it offers:**
- Supports searches using CIN and LLPIN identifiers.
- Helps locate records through unique identification details.
- Makes searches more direct and specific.
- Complements company-name and previous-name search.

**Example:** Users who already know a company's identification number can enter it directly instead of searching through company names.

*Note: The current dataset contains company records and does not include LLP records. LLPIN search support is part of the search capability, subject to the availability of relevant data.*

### 4. 🎯 Advanced Filters – State, Status and Entity Type

When users search through a large collection of records, they may need to narrow the results according to specific requirements.

FileShore provides filtering options that help users refine the company directory.

**Available filtering categories:**
- 📍 **State:** Filter companies based on their registered state.
- 📌 **Company Status:** Narrow results using available company status categories.
- 🏢 **Entity Type:** Filter according to the available company classifications.

**Why it matters:**
- Reduces unnecessary search results.
- Makes browsing more organised.
- Helps users focus on relevant records.
- Improves the overall discovery experience.

### 5. 💡 Helpful No-Results Messages and Search Guidance

A search platform should guide users even when their search does not return a match.

FileShore provides helpful no-results messages and suggestions to make the search experience more informative rather than simply displaying an empty result.

**What it offers:**
- Clear messages when no matching records are found.
- Guidance to try alternative search terms.
- Encourages users to check spelling and search inputs.
- Helps users understand how to improve their search.

This makes the platform easier to use, especially when users are unfamiliar with exact company names or identification numbers.

### 6. 📥 CSV Import and Download Functionality

FileShore includes CSV data-handling capabilities to make company records easier to manage and reuse.

**What it offers:**
- Import supported company data through CSV files.
- Download available company records for external use.
- Work with company information outside the website.
- Support convenient data handling and portability.

This feature makes the platform more practical for users who want to retain, analyse, or work with company records separately.

### 7. 🎨 Responsive and Interactive User Interface with Pagination

FileShore is designed to provide a visually engaging and convenient browsing experience.

The interface combines a colourful design with interactive elements, responsive layouts, and pagination to make the company directory easier to explore.

**What it offers:**
- Modern visual styling and colourful interface elements.
- Responsive layouts for different screen sizes.
- Interactive search and filtering experience.
- Pagination to organise large result sets.
- Smooth browsing without displaying every record on a single page.
- Visual elements and animations that enhance the experience.

The overall design focuses on usability, clarity, and accessibility while keeping company discovery straightforward.

---

## ⚙️ How the Platform Works

The platform follows a simple search-and-discovery workflow:

1. **Open the Website:** Access the FileShore company search interface.
2. **Enter Search Details:** Search using a company name, former name, or identification number.
3. **Refine Results:** Apply state, status, or entity-type filters.
4. **Explore Matches:** Browse the matching company records.
5. **Navigate Pages:** Use pagination to explore additional results.
6. **Manage Data:** Import supported CSV files or download available records.

This workflow brings multiple company discovery methods together in one interface.

---

## 📊 Dataset Overview

The current project includes a dataset of approximately 600 Indian company records.

| Dataset Information | Details |
|---|---|
| Total Records | 600 |
| Private Companies | 506 |
| Public Companies | 94 |
| Previous Company Names | 90 |
| States Represented | 10 |
| Company Status Categories | 4 |
| LLP Records | Not included in the current dataset |

### 📋 Available Data Fields

The dataset includes the following information:

| Field | Description |
|---|---|
| `company_number` | Company identification number |
| `name` | Current company name |
| `old_name` | Previously registered company name, where available |
| `state` | Registered state |
| `incorporated` | Incorporation date |
| `status` | Company status |
| `paid_up_capital_inr` | Paid-up capital in Indian rupees |

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Structures the website and its content |
| CSS3 | Styling, layouts, visual effects, and responsive design |
| JavaScript | Search functionality, filtering, interactions, and pagination |
| CSV Handling | Importing and downloading company records |
| Apache `.htaccess` | Server-level configuration and hosting support |

### 💻 Development Approach

FileShore is implemented as a lightweight browser-based application. Its main website is contained in a single HTML file with the associated styling and JavaScript functionality, making it straightforward to open, test, and modify.

---

## 📂 Repository Structure

```text
fileshore-company-intelligence/
│
├── index.html     # Main company search application
├── README.md      # Project documentation
└── aichats.md     # AI-assisted development chat references
```

### 📁 Project Files Explained

- **`index.html`** – Contains the main website, user interface, search functionality, filtering, pagination, and data-related interactions.
- **`README.md`** – Documents the project purpose, features, technologies, dataset, and usage instructions.
- **`aichats.md`** – Maintains relevant AI-assisted development conversations and project discussion references.

---

## ▶️ Getting Started

You can run the project locally without setting up a complex development environment.

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/fileshore-company-intelligence.git
```

### Step 2: Open the Project Folder

```bash
cd fileshore-company-intelligence
```

### Step 3: Launch the Website

Open `index.html` directly in Google Chrome or another modern web browser.

You can also open the folder in Visual Studio Code and edit the HTML file as needed.

---

## 🎯 Project Objectives

The primary objectives of FileShore are to:

- Simplify the discovery of Indian company records.
- Provide multiple ways to search for company information.
- Improve search flexibility through approximate matching.
- Make company data easier to explore using filters.
- Provide a convenient way to import and download records.
- Deliver a responsive and interactive browsing experience.
- Organise project development documentation and related AI chat references.

---

## 🔮 Future Scope

The platform can be extended with additional capabilities, such as:

- 🔗 Integration with verified and authorised company information APIs.
- 🗄️ Database integration for larger company directories.
- 📈 Company comparison and data analytics.
- 🏷️ More detailed company profiles and information views.
- 🔐 User accounts and personalised search history.
- 🌐 Expanded datasets and additional entity categories.
- 📊 Advanced reporting and data visualisation.

These are potential future enhancements and are not claimed as existing functionality.

---

## ⚠️ Data Disclaimer

FileShore is an independent project developed for company information discovery and data exploration.

The company records included in the current version are based on the project's supplied dataset. The platform is not an official Ministry of Corporate Affairs (MCA) website and does not currently represent a live integration with the MCA database.

Users should independently verify company information through authorised and official sources before relying on it for legal, financial, or business decisions.

---

## 👩‍💻 Project Author

**Sree Pralaya**  
Computer Science and Engineering

---

## 💬 Project Documentation

The `aichats.md` file contains relevant AI-assisted development conversations and references associated with the project.

It provides additional context about the development process, feature discussions, design decisions, and project improvements.

---

### ✨ Final Note

FileShore – Company Intelligence brings intelligent search, structured company records, flexible filtering, and a modern browsing experience together in one platform.

**Making company discovery simpler, smarter, and more accessible.** 🚀

⭐ If you find this project interesting, feel free to explore the repository and its features!
