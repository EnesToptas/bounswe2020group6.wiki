# Glossary
* **Annotation:** A note by way of explanation or comment added to a text, diagram or image.
* **User:** A person capable of contributing to or collaborating with others Projects/Papers, and has their own profile page. Authentication is required. There are 2 types of users, personal and corporal(institutional).
* **Events:** The news about upcoming conferences, meetings and important dates.
* **Guest:** The user who is able to view Projects/Papers and see people's profile pages. No Authentication is required.
* **Profile:** A visual display of personal data associated with a specific user.
* **Search:** Find semantically similar users and Projects/Papers on the context information provided in the semantic tags.
* **Password:** Consists of at least six characters (the more the merrier) that are a combination of letters and numbers.

# **Project Requirements**

***
## **1. Functional Requirements**
* ### **1.1 User Requirements**
  * #### **1.1.1 Guests**
    * **1.1.1.1** Guests shall be able to search and see public papers or projects
    * **1.1.1.2** Guests should be able to see profile pages of authors, contributors and collaborators of papers and projects
    * **1.1.1.3** user can search related information about the upcoming conferences or journal
special issues
    * **1.1.1.4 Registration**
      * **1.1.1.4.1** Guests should be able to register
      * **1.1.1.4.2** Basic user shall provide name, surname, email and password
      * **1.1.1.4.3** User shall validate account via e-mail.
      * **1.1.1.4.4** Users which are academicians should provide university name they're working and academic area they're studying also they should upload two photos of themselves
      * **1.1.1.4.5** Users which are academicians should provide TC number.
  
  * #### **1.1.2 Registered Users**
    * **1.1.2.1** User shall login by email and password provided 
    * **1.1.2.2** User can send request to join the team of authors
    * **1.1.2.3** User can accept or reject requests to join the team of authors
    * **1.1.2.4** User can invite any academicians to participate
    * **1.1.2.5** user can search related information about the upcoming conferences or journal
special issues

  * #### **1.1.x Home Page**
     * **1.1.x.1** There should be Paper/Project Page section
     * **1.1.x.2** There should be Search Page section 
     * **1.1.x.3** There should be Creating/Editing Page section

  * #### **1.1.x Profile Page**
     * **1.1.x.1** Users shall provide information about:
       * **1.1.x.1.1** The research area
       * **1.1.x.1.2** Recent publications
       * **1.1.x.1.3** Affiliation
     * **1.1.x.2** Users shall be able to link their Google Scholar or ResearchGate accounts.  
     * **1.1.x.3** Users shall be able to edit their own profile page. 
     * **1.1.x.4** Users shall be able to see invitations that are sent from the other users. 
     * **1.1.x.5** Users shall be able to see messages that are sent from the other users. 
     * **1.1.x.6** Users shall be able to see ratings and comments that are made by other users concerning their behavior and experiences. 

  * #### **1.1.x Creating / Editing Page**
    - **1.1.x.1** Authors shall be able to share information about:
      - **1.1.x.1.1** Topic of the research
      - **1.1.x.1.2** Deadline of submission
      - **1.1.x.1.3** Milestones
      - **1.1.x.1.4** Codes
      - **1.1.x.1.5** Documents
      - **1.1.x.1.6** Result plots / figures
      - **1.1.x.1.7** Required skills in order to apply.
      - **1.1.x.1.8** If the project is funded or not.
    - **1.1.x.2** Author shall be able to add a summary part.
    - **1.1.x.3** Author shall be able to state the type of the content (Paper or Project).
    - **1.1.x.4** Author shall be able to state whether project/paper is private or public.
    - **1.1.x.5** Author shall be able to add co-authors and contributors during creation of a project.
    - **1.1.x.6** Author shall be able to add tags related to project/paper.
    - **1.1.x.7** Collaborators shall be able to track the information shared by corresponding author.  
    - **1.1.x.8** Collaborators shall be able to prepare document or article for submission simultaneously.

  * #### **1.1.x Search Page**
     * **1.1.x.1** Users shall be able to search:
       * **1.1.x.1.1** Other users
       * **1.1.x.1.2** Papers
       * **1.1.x.1.3** Projects
       * **1.1.x.1.4** Conferences
       * **1.1.x.1.5** Journals
     * **1.1.x.2** Users shall be able to filter contents according to:
       * **1.1.x.2.1** Research area
       * **1.1.x.2.2** Topic
       * **1.1.x.2.3** Scope
       * **1.1.x.2.4** Difficulty
     * **1.1.x.3** Users shall be able to find related posts searching related keywords.
     * **1.1.x.4** Users shall be able to see papers/journals/projects/conferences that they are interested in.
 
  
  * #### **1.1.x Paper/Project Page**
     * **1.1.x.1** Users shall be able to create a new paper.
     * **1.1.x.2** Users shall be able to create a new project.
     * **1.1.x.3** Users shall be able to see the status of his/her paper(s).
     * **1.1.x.4** Users shall be able to see the status of his/her project(s).
     * **1.1.x.5** Users shall be able to edit the specifications of his/her paper(s).
     * **1.1.x.6** Users shall be able to edit the specifications of his/her project(s).
     * **1.1.x.7** Users shall be able to see his/her paper(s) in progress.
     * **1.1.x.8** Users shall be able to see his/her project(s) in progress.
 
* ### **1.2 System Requirements**
  * #### **1.2.1 Search & Recommendation**
    * **1.2.1.1** System shall support basic search of the available content.
    * **1.2.1.2** System shall support semantic search.
    * **1.2.1.3** System shall provide a tagging system.
    * **1.2.1.4** System shall provide a filtering system.
    * **1.2.1.5** System shall provide recommendation system based on the user activities and profile.

	  
  * #### **1.2.2 Homepage**                                                                          
      * **1.2.2.1** System shall provide a homepage for each registered user according to the user's interests.
      * **1.2.2.2** System shall provide a homepage that enables registered users to see upcoming events, news about projects and papers, and such.
      * **1.2.2.3** System shall provide a login page for those who are not registered or signed in.

	  
  * #### **1.2.3 Profile Page**                                                                          
      * **1.2.3.1** System shall provide a profile page for each registered user, showcasing their interests, past contributions to projects and papers, their contacts and their related links (such as Google Scholar).
      * **1.2.3.2** System shall retrieve information (citations, h-index and etc.) of a user from their Google Scholar/ResearchGate pages.

	  
  * #### **1.2.2 Events**                                                                          
      * **1.2.2.1** Minor 1
      * **1.2.2.2** Minor 2

	  
  * #### **1.2.2 Project/Paper Page**                                                                          
      * **1.2.2.1** Minor 1
      * **1.2.2.2** Minor 2

## **2. Nonfunctional Requirements**
* ### **2.1 Annotations**
    * **2.1.1** System shall support [W3C Web Annotation Protocol](https://www.w3.org/TR/annotation-protocol/)
    * **2.1.2** System shall follow [W3C Web Annotation Data Model](https://www.w3.org/TR/annotation-model/)
* ### **2.2 Nonfunctional Reqs 2**
    * **2.2.1** Minor 1
    * **2.2.2** Minor 2  
	
	
	  
	  
## **3. Questions to Customer** 
* **3.1 Q1**: Should there be guest users on the platform?
* **3.2 Q2**: Should there be companies/institutes on the platform?
* **3.3 Q3**: What are the main differences between a paper and a project?
* **3.4 Q4**: Can a registered user both collaborate on someone else's paper/project and post paper/project topic for other registered users to collaborate on?
* **3.5 Q5**: Who should be able to comment on users' profiles ?
* **3.6 Q6**: Who should be able to see that a paper/project is in progress ?
* **3.7 Q7**: When a registered user requests to join a team of authors to collaborate on a paper/project, should the system automatically decide whether the collaborator is qualified or not according to the requirements of the paper/project or should it be handled by the owner of the paper/project topic?
* **3.8 Q8**: Should a registered user be able to hide the comments and ratings on his/her profile page?
* **3.9 Q9**: Should a registered user be able to collaborate on more than one paper/project?
* **3.10 Q10**: Should a registered user be able to have more than one paper/project topic posted?
* **3.11 Q11**: Should a registered user specify a deadline for requests for his/her papers/projects?
* **3.12 Q12**: Should a registered user be able to delete a paper/project that is in progress?
* **3.13 Q13**: Should a registered user be able to edit the specifications of a paper/project that is in progress?
* **3.14 Q14**: Should a registered user be able to invite another registered user to collaborate on a paper/project that is in progress?
* **3.15 Q15**: Should there be a follow-unfollow system for the users on the platform? If so,
    * **3.15.1 Q15.1**: Can a registered user's profile be seen by anyone?
    * **3.15.2 Q15.2**: Should a registered user be able to approve and reject a follow request?
    * **3.15.3 Q15.3**: Should a registered user be able to see papers/projects posted without following the users who posted them? If so,
        * **3.15.3.1 Q15.3.1**: Should he/she be able to request to join papers/projects without following the users who posted them?
    * **3.15.4 Q15.4**: Should a registered user be able to invite another registered user for collaboration without following him/her?
* **3.16 Q16**: Should a user can be added to a project during the creation?
* **3.17 Q17**: Should there be an unrelated tag report system?

	  
	  
