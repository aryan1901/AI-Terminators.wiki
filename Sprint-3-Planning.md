<h2>Sprint 3 Backlog</h2>

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Sprint 3 Story / Task</th>
      <th>Status</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>S3-01</td><td>Complete application UI across main screens</td><td>Done</td></tr>
    <tr><td>S3-02</td><td>Finish all backend APIs and integrations</td><td>Done</td></tr>
    <tr><td>S3-03</td><td>Implement voice translation functionality</td><td>Done</td></tr>
    <tr><td>S3-04</td><td>Integrate Text-to-Speech (TTS)</td><td>Done</td></tr>
    <tr><td>S3-05</td><td>Build profile page UI</td><td>Done</td></tr>
  </tbody>
</table>

## User Stories and Acceptance Criteria

### US-1: Authentication Access
**User Story:**  
As a user, I want to register and log in securely so that I can access the AI Toolkit Hub.

**Acceptance Criteria:**  
Given the user is not registered  
When the user enters valid details  
Then the account is created successfully  

Given the user enters valid credentials  
When logging in  
Then the user is redirected to dashboard  

---

### US-2: Voice Translation
**User Story:**  
As a user, I want to translate voice/text into another language.

**Acceptance Criteria:**  
Given the user provides voice/text input  
When translation is requested  
Then translated output is displayed  

And system supports multiple languages  

---

### US-3: Text-to-Speech (TTS)
**User Story:**  
As a user, I want to hear text as audio.

**Acceptance Criteria:**  
Given text input is provided  
When TTS is triggered  
Then audio is generated  

And playback is smooth  

---

### US-4: Complete Product UI
**User Story:**  
As a user, I want a clean UI.

**Acceptance Criteria:**  
Given user navigates application  
When switching screens  
Then UI loads without errors  

And navigation is smooth  

<h2>Sprint 3 Test Cases</h2>

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Area</th>
      <th>Test Action</th>
      <th>Expected Result</th>
      <th>Outcome</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>TC-01</td><td>Authentication</td><td>Register with valid data</td><td>Account created successfully</td><td>Pass</td></tr>
    <tr><td>TC-02</td><td>Authentication</td><td>Login with credentials</td><td>User redirected to app</td><td>Pass</td></tr>
    <tr><td>TC-03</td><td>UI Navigation</td><td>Navigate screens</td><td>Seamless navigation</td><td>Pass</td></tr>
    <tr><td>TC-04</td><td>API Integration</td><td>Trigger APIs</td><td>Valid response returned</td><td>Pass</td></tr>
    <tr><td>TC-05</td><td>Voice Translation</td><td>Translate voice/text</td><td>Accurate translation</td><td>Pass</td></tr>
    <tr><td>TC-06</td><td>TTS</td><td>Generate audio</td><td>Clear audio output</td><td>Pass</td></tr>
  </tbody>
</table>

## Sprint 3 Metrics

- Committed Tasks: 6  
- Completed Tasks: 6  
- Completion Rate: 100%  

- Team Velocity: 6 deliverables  
- Historical Velocity: ~3 deliverables per sprint  

## Sprint 3 Retrospective

### What Went Well
- UI fully completed  
- Backend APIs fully integrated  
- Voice translation implemented successfully  
- Text-to-Speech working smoothly  
- Authentication and profile features stable  

### Final Outcome
The project was successfully completed with all core functionalities delivered and ready for demonstration.

## Final Deliverables
- Fully functional AI Toolkit Hub  
- Integrated AI features (Translation, TTS, Flashcards)  
- Complete UI and backend  
- Deployment-ready system  
