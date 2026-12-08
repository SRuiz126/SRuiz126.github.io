# Computer Science ePortfolio

**Sergio Ruiz — Southern New Hampshire University**

### Portfolio Navigation

- [Professional Self-Assessment](#professional-self-assessment)
- [Capstone Project](#capstone-project-travlr-getaways)
- [Code Review](#code-review)
- [Enhancement One: Software Design and Engineering](#enhancement-one-software-design-and-engineering)
- [Enhancement Two: Algorithms and Data Structures](#enhancement-two-algorithms-and-data-structures)
- [Enhancement Three: Databases](#enhancement-three-databases)
- [GitHub Projects](#github-projects)

---


## Professional Self-Assessment
My journey toward earning my bachelor's degree in Computer Science at SNHU started in 2019. Although my journey has not always been straightforward, I have continued working toward my goal of starting a career in technology. Throughout the program, I have gained experience in software development, databases, algorithms, software testing, and security. Putting this ePortfolio together has made me realize how much I have learned since starting my degree and how I can apply those skills in my future career.

My professional background is in retail management, but my goal is to transition into information technology, specifically systems administration and networking. Eventually, I would like to own a managed service provider that helps businesses manage and maintain their technology. While I am more interested in IT infrastructure than software development, I believe the programming and problem solving skills I have developed throughout this program will help me become a better IT professional.

### Collaboration and Communication

Working in retail management has given me several years of experience leading teams, communicating expectations, providing feedback, and solving problems. One thing I have learned is that not everyone learns or understands information the same way. Sometimes I need to adjust how I communicate depending on who I am working with. I believe this is something that will carry over into my IT career, especially when working with users who may not have a technical background.

Throughout my degree program, I have also learned the importance of understanding requirements and communicating the reasoning behind technical decisions. A solution may work from a technical standpoint, but it also needs to meet the needs of the people using it.

During my capstone, I created an enhancement plan, recorded a code review, and documented the changes I made to my application. Recording the code review gave me an opportunity to practice explaining how my code worked, what needed improvement, and how I planned to make those improvements. Receiving feedback from my instructor throughout the course also helped me evaluate my progress.

My capstone development was completed independently, but it helped me understand how clear documentation, meaningful code comments, and code reviews can make it easier for other developers to understand and maintain an application.

Although I worked independently on my capstone, receiving feedback from my instructor helped me understand the value of having someone else review my work. Explaining my planned enhancements through my code review gave my instructor an opportunity to evaluate my approach before I moved forward. In a team environment, I would use these same practices by asking for feedback, reviewing other developers' code, and discussing different approaches before making changes. My experience in retail management has also taught me that listening to different perspectives can lead to better decisions, especially when working toward a common goal.

### Data Structures and Algorithms

Before starting this program, I did not realize how much thought goes into deciding how information should be stored and processed within an application. Throughout my coursework, I learned that there can be several ways to solve the same problem and that some approaches may be more efficient than others.

For example, in my CS 320 Software Testing, Automation, and Quality Assurance course, I developed contact, task, and appointment services using Java. I worked with HashMaps to store and access records using unique identifiers. These projects helped me understand how selecting an appropriate data structure can make it easier to retrieve, update, and manage information.

I built upon these skills during my capstone by adding search, filtering, sorting, and relevance ranking to Travlr Getaways. A decision I made was to perform these operations within the administrative application. This worked well for the small number of trips in my application. However, if the application were to grow and contain thousands of trips, I would consider moving these operations to the server or database to improve scalability.

This enhancement taught me to think beyond whether my code works and consider how it might perform as an application grows.

### Software Engineering and Databases

One of the biggest things I have learned throughout this program is that getting an application to work is only part of software development. Testing, troubleshooting, documentation, and maintaining existing functionality are just as important.

In CS 320, I used JUnit to test the contact, task, and appointment services I developed. I tested both valid and invalid inputs, including duplicate identifiers, incorrect field lengths, and invalid appointment dates. Before working on these assignments, I mainly focused on whether my code produced the expected results. Writing these tests helped me understand the importance of also considering what could go wrong and how an application should respond.

In CS 465, Full Stack Development, I gained experience working with MongoDB, Express, Angular, and Node.js. This course helped me understand how the different parts of an application communicate with each other. It also taught me that troubleshooting an issue is not always as simple as finding an error in one file. Sometimes the issue can be related to the user interface, the API, or the database.

For my database enhancement, I learned how to migrate existing data, implement database validation, and use aggregation pipelines to generate reports. I successfully converted all five existing trip prices from strings to numbers and passed six database validation tests.

One thing that stood out to me during this enhancement was learning that changing a database schema does not automatically update information that is already stored. I had to migrate the existing records and verify the results before moving forward. I also had to make sure the changes did not interfere with the functionality I had implemented during my previous enhancements.

These are skills that I believe will be useful in IT, where troubleshooting and making changes to existing systems without disrupting users are important responsibilities.

### Security Mindset

My coursework has also changed the way I think about security. Earlier in my degree program, I was more concerned with getting my applications to work. As I progressed through the program, I started paying more attention to how applications could be misused and what steps could be taken to prevent problems.

During my capstone, I improved input validation, implemented JWT authentication for protected API routes, and reviewed dependency vulnerabilities. I also added validation directly within MongoDB because I learned that relying only on the user interface is not enough to protect the integrity of the data.

While reviewing the application's dependencies, I was able to reduce the number of reported backend vulnerabilities from 15 to four. I documented the four remaining critical findings in my README rather than ignoring them. Although I could not resolve every vulnerability, I learned the importance of identifying security risks, documenting them, and recognizing when additional work is needed.

I believe developing a security mindset will be especially important in my future IT career. Whether I am supporting users, managing systems, or maintaining a network, I will need to consider how my decisions could affect the security and reliability of an organization.

### Capstone Artifacts

The artifact I selected for my ePortfolio is Travlr Getaways, a full stack travel application that I originally developed in CS 465. I chose this application because it gave me an opportunity to improve an existing project while demonstrating the skills I have developed in three different areas of computer science.

My first enhancement focused on software design and engineering. I added the ability to delete trips, improved input validation, added clearer success and error messages, and implemented duplicate trip code prevention. My goal was to make the administrative application more reliable and easier to use.

My second enhancement focused on algorithms and data structures. I added searching, maximum budget filtering, numeric price sorting, and relevance ranking. These features made it easier for someone managing travel packages to find and organize trip information.

My third enhancement focused on databases. I improved how trip prices were stored, added database validation, created migration scripts, and developed a reporting dashboard using MongoDB aggregation pipelines. I also protected the reporting endpoint using JWT authentication.

I chose to build each enhancement on top of the previous one because I wanted the final application to demonstrate my progress throughout the capstone. Together, these enhancements show how I can evaluate an existing application, identify areas for improvement, implement changes, and test those changes without losing existing functionality.

The following sections of my ePortfolio include my code review, original and enhanced source code, and narratives explaining the changes I made and what I learned throughout the process.

As I look back at my time in the Computer Science program, I am proud of how much I have learned and how far I have come. There were times when I struggled with assignments or spent more time troubleshooting an issue than I expected. However, those experiences helped me become more comfortable with solving problems and learning from my mistakes.

Completing this program has given me a stronger technical foundation and more confidence as I prepare to transition from retail management into IT. I know there is still a lot for me to learn, but I feel better prepared to take that next step. I plan to continue developing my technical skills, earning industry certifications, and gaining hands on experience as I work toward my long term goal of owning a managed service provider.

[Download Professional Self-Assessment (Word)](Professional%20Self-Assessment.docx)

---


## Capstone Project: Travlr Getaways

For my CS-499 capstone, I enhanced my Travlr Getaways application, originally developed in CS-465 Full Stack Development I.

My enhancements focused on three areas:

- **Software Design and Engineering:** Improving application functionality, validation, and error handling.
- **Algorithms and Data Structures:** Implementing searching, sorting, filtering, and relevance ranking.
- **Databases:** Improving data integrity, database functionality, security, and reporting using MongoDB.

The following sections contain my code review video, original and enhanced source code, and narratives explaining my improvements and what I learned throughout the capstone.


# Code Review

My CS-499 code review walks through the original Travlr Getaways application, identifies areas for improvement, and explains the enhancements planned for software design and engineering, algorithms and data structures, and databases.

[Watch My CS-499 Code Review Video](https://youtu.be/d36MQfsnhnU)

## Enhancement One: Software Design and Engineering

**Artifact:** Travlr Getaways (CS-465 Full Stack Development I)

For this enhancement, I focused on improving the functionality,
reliability, and usability of the Travlr Getaways administrative
application.

### Improvements

- Added trip deletion with a confirmation message.
- Improved input validation for adding and editing trips.
- Added clearer success and error messages.
- Implemented backend duplicate trip code prevention.
- Tested application functionality and authenticated API requests.

These improvements demonstrate my software engineering,
problem-solving, troubleshooting, and security skills.

### Artifact and Narrative

- [Original Source Code (ZIP)](Travlr%20enhancement%201Original.zip)
- [Enhanced Source Code (ZIP)](Travlr%20enhancement%201%20Enhanced.zip)
- [Enhancement One Narrative (Word)](Enhancement%20One%20Narrative.docx)

## Enhancement Two: Algorithms and Data Structures

**Artifact:** Travlr Getaways (CS-465 Full Stack Development I)

For this enhancement, I focused on improving the efficiency,
functionality, and usability of the Travlr Getaways administrative
application through algorithms and data structures.

### Improvements

- Implemented case insensitive trip search.
- Added maximum budget filtering.
- Implemented numeric price sorting in ascending and descending order.
- Added relevance scoring to improve search results.
- Created a reusable TypeScript utility for searching, filtering, and sorting.
- Tested combined filters and verified existing application functionality.

These improvements demonstrate my algorithm design,
data structures, problem-solving, and software testing skills.

### Artifact and Narrative

- [Original Source Code (ZIP)](Travlr%20Enhancement%202%20Original.zip)
- [Enhanced Source Code (ZIP)](Travlr%20Enhancement%202%20Enhanced.zip)
- [Enhancement Two Narrative (Word)](Enhancement%20Two%20Narrative.docx)

## Enhancement Three: Databases

**Artifact:** Travlr Getaways (CS-465 Full Stack Development I)

For this enhancement, I focused on improving data integrity,
database functionality, security, and reporting capabilities
within the Travlr Getaways application.

### Improvements

- Migrated existing trip prices from strings to numeric values.
- Implemented data validation in Mongoose and MongoDB.
- Created database migration and validation scripts.
- Implemented MongoDB aggregation pipelines for trip statistics.
- Added a reporting dashboard that displays trip and resort statistics.
- Protected the reporting endpoint using JWT authentication.
- Improved database seeding and reviewed dependency vulnerabilities.
- Passed six database validation tests and verified existing application functionality.

These improvements demonstrate my database management,
data integrity, problem solving, software testing, and
security skills.

### Artifact and Narrative

- [Original Source Code (ZIP)](Travlr%20Enhancement%203%20Original.zip)
- [Enhanced Source Code (ZIP)](Travlr%20Enhancement%203%20Enhanced.zip)
- [Enhancement Three Narrative (Word)](Enhancement%20Three%20Narrative.docx)


# GitHub Projects

You can view my programming projects on my [GitHub Profile](https://github.com/SRuiz126)
