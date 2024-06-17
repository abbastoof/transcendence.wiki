Rough roadmap for the project, can be subjected to change depending on progress and any things that may or may not happen.

#### Project Phases

1. **Setup and Initial Prototyping**
2. **Authentication, User Management, and Prototyping Local Tournament Mode**
3. **Frontend Development and Basic Game Logic**
4. **Matchmaking, Live Chat, and Friend Management**
5. **Security and Validation, Advanced 3D Graphics and ensuring requirements are met**
6. **Integration and Testing**
7. **Final Integration and Deployment**

#### Detailed Roadmap

#### Phase 1: Setup and Initial Prototyping (Weeks 1-2) (3.6-16.6)
- **Tasks:**
  - **DevOps Setup:**
    - Set up project repository and initialize Git.
    - Install necessary tools (Docker, etc.).
    - Create Docker setup.
  - **Initial Prototyping:**
    - Backend TeamStart setting up Django framework.
    - Frontend Team: Experiment with UI concepts and design.
  - **Game Design:**
    - Game Team: Define game mechanics and interactions.
- **Duties:**
  - DevOps Team: Repository setup and tool installation
  - Backend Team: Django setup and initial backend architecture
  - Frontend Team: Initial UI/UX design and concept exploration
  - Game Team: Game mechanics and interaction design

#### Phase 2: Authentication, User Management, and Prototyping Local Tournament Mode (Weeks 3-4) (17.6-30.6)
- **Tasks:**
  - **User Management:**
    - Implement user registration, login, and authentication using Django.
    - Frontend Team: Create UI/UX elements for user management and authentication.
  - **Prototyping Local Tournament Mode:**
    - Prototype UI/UX for local tournament functionalities.
      - Implement temporary data structure for tournament management.
      - Simulate match results for testing.
  - **Game Logic:**
    - Set up WebSocket communication for real-time updates.
    - Develop server-side game logic using Django.
    - Integrate Three.js for game rendering and state synchronization using the existing 3d prototype.
  - **Game History Database:**
    - Plan architecture for game history and stats database.
    - Implement basic functionality for viewing match history.
- **Duties:**
  - Backend Team: User authentication and game logic development
  - Frontend Team: User management UI/UX and tournament mode prototyping
  - Game Team: Game logic integration and WebSocket setup

#### Phase 3: Frontend Development and Basic Game Logic (Weeks 5-6) (1.7.-14.7.)
- **Tasks:**
  - **Game Interface:**
    - Develop game interface using HTML5 Canvas and Three.js.
      - Integrate Three.js canvas into the application.
    - Implement basic UI/UX enhancements for local tournament mode.
  - **User Management / Friend Management:**
    - Start implementing basic friend management features (add, remove friends).
      - Enable players to challenge friends to games.
  - **Game history database:**
    - Create database for saving online game history and stats.
  - **Server side Pong:**
    - Refine game mechanics and implement additional features.
    - Ensure local 1vs1 works properly.
    - Test remote 1vs1 once friend management/challenging is functional.
    - Implement latency handling.
    - Ensure server-side database receives game results from server-side pong correctly at the end of the online 1vs1 game.
- **Duties:**
  - Frontend Team: Game interface development and local tournament UI/UX enhancements.
  - Game Team: Game logic refinement and integration.
  - Frontend team: Initiating friend management and challenging friends to games implementation.
  - Backend Team: API development for friend management and game challenges.

#### Phase 4: Matchmaking, Live Chat, and Friend Management (Weeks 7-8) (15.7.-28.7)
- **Tasks:**
  - **Matchmaking:**
    - Develop and integrate matchmaking logic to allow users to play 1vs1 with a random player.
  - **Live Chat:**
    - Implement live chat feature for real-time communication.
    - Private messages between friends.
    - Lobby chatroom (optional).
  - **Online Multiplayer Polish:**
    - Improve synchronization and latency handling.
    - Enhance gameplay experience based on early feedback.
- **Duties:**
  - Matchmaking logic, live chat, and friend management system setup.
  - Collaboration: Ensure integration with backend for data management and frontend for user interaction.

#### Phase 5: Security and Validation, Advanced 3D Graphics and ensuring requirements are met (Week 9) (29.7-4.8)
- **Tasks:**
  - **Security Implementation:**
    - Elina (Security): Implement WAF/ModSecurity and HashiCorp Vault for secrets management.
    - Ensure GDPR compliance.
  - **Validation:**
    - Backend Team: Validate user inputs on client and server sides.
    - Frontend Team: Validate UI/UX and security considerations.
  - **Advanced 3D Graphics:**
    - Enhance game visuals to create an immersive gameplay experience.
  - **Project and module requirements:**
    - Ensure minimum technical requirements of the project are met.
    - Ensure requirements for our chosen modules are met.
- **Duties:**
  - Elina: Security measures implementation and compliance.
  - Backend Team: Input validation and security checks.
  - Frontend Team: UI/UX validation and security considerations.
  - Otto: Do 3d gfx
  - Everyone: Ensure technical and module requirements are met.

#### Phase 6: Integration and Testing (Weeks 10-11) (5.8 - 11.8)
- **Tasks:**
  - **Integration:**
    - Full Team: Integrate frontend, backend, databases, and third-party services.
    - Verify API and third-party integrations.
  - **Testing:**
    - Conduct comprehensive end-to-end testing.
    - Perform security and compliance checks.
    - Validate data integrity and migration.
    - Test application performance under load (may require inviting people to test the server, requires deploying site online).
- **Duties:**
  - Full Team: System integration, performance optimization, and testing.
  - QA Team: Quality assurance and performance testing under various conditions.

#### Phase 7: Final Integration and Deployment (Weeks 12-13) (12.8 - 25.8)
- **Tasks:**
  - **Final Polish:**
    - Full Team: Address any remaining bugs or issues.
  - **Deployment:**
    - DevOps Team: Configure Docker container for deployment and test deployment process.
  - **Documentation:**
    - Full Team: Finalize deployment documentation and user guides.
- **Duties:**
  - DevOps Team: Deployment setup and configuration.
  - Full Team: Final bug fixing, performance optimization, and user acceptance testing.
  - Documentation Team?: Completion of deployment documentation.

### Considerations:
- **Flexibility:** Leave room for adjusting priorities and addressing unexpected challenges as the project progresses.
- **Communication:** Maintain open communication among teams to ensure smooth coordination and task completion.
- **Continuous Improvement:** Implement feedback loops to improve both technical implementation and user experience throughout each phase.