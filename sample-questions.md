# AB-620 Sample Questions with Answers

20 worked practice questions for the **Microsoft Certified: AI Agent Builder Associate (AB-620)** exam. Try each one before you open the answer.

For many more, with the same explanation on every option, use the [AB-620 practice questions](https://www.savemycert.com/practice/ai-agent-builder-associate/?utm_source=github&utm_medium=readme&utm_campaign=ab-620-study-guide) on SaveMyCert.

## Question 1

*Plan and configure agent solutions*

**A garden retailer is building a Copilot Studio agent for the chat window on its public website. Shoppers ask about store hours, delivery areas and the returns policy, all of which is already published on the site. Shoppers have no accounts with the retailer and must be able to chat without signing in. Which user authentication option should the agent use?** Choose one.

- **a.** Authenticate manually with Microsoft Entra ID
- **b.** No authentication
- **c.** Authenticate with Microsoft
- **d.** Authenticate manually with Generic OAuth 2

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Manual Entra ID sign-in suits employees or partners with work accounts. Anonymous shoppers have no account in the retailer's directory, so they would be blocked.
- **b** ✅ Public information and anonymous visitors are exactly what this option is for: anyone who has the link (or finds the chat on the website) can talk to the agent, and it can reach only public resources.
- **c** ❌ This sets up Microsoft Entra ID sign-in for Teams, SharePoint, Power Apps and Microsoft Copilot. Shoppers have no Entra accounts and the agent is on a public website, not one of those channels.
- **d** ❌ Generic OAuth 2 needs an identity provider the shoppers sign in to. The retailer gives shoppers no accounts, and the stem requires chatting without signing in.

**The concept.** Copilot Studio offers three user authentication options: No authentication, Authenticate with Microsoft and Authenticate manually (Microsoft Entra ID variants or any Generic OAuth 2 provider).

**Why this is correct.** The audience is anonymous and the content is public, so the agent needs no identity for the user. No authentication lets anyone with the link chat with the agent and limits it to public information. Both Microsoft and manual options assume users have an account to sign in with, which shoppers here don't have.

**How to reason it out**

1. Identify the audience: anonymous members of the public.
2. Identify the data: already public, nothing user-specific.
3. Recall that No authentication allows anyone with the link to chat and restricts the agent to public resources.
4. Reject the options that need a work account or an identity provider account.

> **Exam tip:** Anonymous visitors plus public information means No authentication; anything user-specific needs sign-in.

</details>

📖 Learn this topic: [Plan a Copilot Studio Agent Solution for AB-620: Integration, Identity, Channels, Governance, Reuse and Audiences](https://www.savemycert.com/revision/ai-agent-builder-associate/ab-620-plan-copilot-studio-agent-solution/?utm_source=github&utm_medium=readme&utm_campaign=ab-620-study-guide)

---

## Question 2

*Plan and configure agent solutions*

**Contoso is planning an HR policy agent for its 4,000 employees, who will use it in Microsoft Teams and Microsoft Copilot. The HR team wants to choose which employee groups can chat with the agent by sharing it, and the makers don't want to register or configure an identity provider app themselves. Which authentication approach should the plan specify?** Choose one.

- **a.** Authenticate manually with Generic OAuth 2, with Require users to sign in
- **b.** Authenticate manually with Microsoft Entra ID V2, with Require users to sign in
- **c.** No authentication, then share the agent with the employee groups
- **d.** Authenticate with Microsoft, then share the agent with the employee groups

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ With Generic OAuth 2, any user who signs in can chat; sharing doesn't control which specific users in the organization can use the agent. It also needs manual provider configuration.
- **b** ❌ This can control access through sharing, but it requires the makers to set up an app registration and client credentials themselves, which the stem rules out.
- **c** ❌ With No authentication anyone who has the link can chat, and sharing can't control which users in the organization chat with the agent. It also can't publish to the Teams + Microsoft 365 channel.
- **d** ✅ This option configures Microsoft Entra ID sign-in for Teams, SharePoint, Power Apps and Microsoft Copilot with no manual setup, and agent sharing then controls who in the organization can chat with it.

**The concept.** The authentication option decides both how users sign in and whether agent sharing can control who in the organization chats with the agent.

**Why this is correct.** Authenticate with Microsoft is the default for new agents and sets up Entra ID sign-in for Teams and Microsoft Copilot automatically, and because users are already signed in, sharing controls who can chat. Manual Entra ID V2 could also restrict access through sharing but needs an app registration, which breaks the no-setup constraint. Generic OAuth 2 and No authentication don't let sharing decide who chats.

**How to reason it out**

1. Note the channels: Teams and Microsoft Copilot, used by employees.
2. Note the two constraints: access controlled by sharing, and no manual identity provider setup.
3. Recall that Authenticate with Microsoft covers Teams and Copilot automatically and works with sharing.
4. Eliminate manual Entra ID (needs setup) and the options where sharing can't restrict who chats.

> **Exam tip:** For employees in Teams and Microsoft Copilot, Authenticate with Microsoft plus sharing gives controlled access with no app registration to manage.

</details>

📖 Learn this topic: [Plan a Copilot Studio Agent Solution for AB-620: Integration, Identity, Channels, Governance, Reuse and Audiences](https://www.savemycert.com/revision/ai-agent-builder-associate/ab-620-plan-copilot-studio-agent-solution/?utm_source=github&utm_medium=readme&utm_campaign=ab-620-study-guide)

---

## Question 3

*Plan and configure agent solutions*

**Fabrikam embeds a Copilot Studio agent on its employee intranet, a custom website it hosts itself. One topic sends the signed-in user's token to an internal API so the API can return that employee's leave balance. Only Fabrikam employees, who all have Microsoft Entra ID accounts, may use the agent, and they must sign in before the first message. Which configuration meets these requirements?** Choose one.

- **a.** Authenticate manually with Generic OAuth 2, and turn off Require users to sign in
- **b.** Authenticate with Microsoft, and turn on Require users to sign in
- **c.** Authenticate manually with Microsoft Entra ID V2, and turn on Require users to sign in
- **d.** Authenticate with Microsoft, and pass User.AccessToken to the API in the topic

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ With sign-in off, the agent doesn't ask users to sign in until a topic needs it, which breaks the sign-in-first requirement. Entra ID is also the employees' real identity provider.
- **b** ❌ Require users to sign in isn't available with Authenticate with Microsoft, which covers only Teams, SharePoint, Power Apps and Microsoft Copilot and doesn't expose User.AccessToken.
- **c** ✅ Manual authentication works on channels such as a custom website, exposes User.AccessToken to topics, and Require users to sign in makes users authenticate before chatting.
- **d** ❌ User.AccessToken isn't available with Authenticate with Microsoft, and that option doesn't set up sign-in on a self-hosted custom website.

**The concept.** Authenticate with Microsoft is automatic but limited to Microsoft channels and gives topics only User.Id and User.DisplayName; Authenticate manually works on other channels and provides User.AccessToken and Require users to sign in.

**Why this is correct.** Two facts decide this item. First, a custom website isn't one of the channels Authenticate with Microsoft configures, so the agent needs Authenticate manually. Second, only manual authentication exposes User.AccessToken, which the topic needs for the API call. Require users to sign in, available only with manual authentication, makes employees sign in before the first message. Choosing Microsoft Entra ID as the provider matches the employees' accounts.

**How to reason it out**

1. List the requirements: custom website, user token for an API, employees only, sign in first.
2. Recall which channels Authenticate with Microsoft covers and that it doesn't provide User.AccessToken.
3. Recall that Require users to sign in exists only for Authenticate manually.
4. Pick manual Entra ID with Require users to sign in turned on.

> **Exam tip:** Need a user token or a non-Microsoft channel? Use Authenticate manually; Authenticate with Microsoft is for Teams, SharePoint, Power Apps and Microsoft Copilot.

</details>

📖 Learn this topic: [Plan a Copilot Studio Agent Solution for AB-620: Integration, Identity, Channels, Governance, Reuse and Audiences](https://www.savemycert.com/revision/ai-agent-builder-associate/ab-620-plan-copilot-studio-agent-solution/?utm_source=github&utm_medium=readme&utm_campaign=ab-620-study-guide)

---

## Question 4

*Plan and configure agent solutions*

**A finance team wants a Copilot Studio workflow that compiles the open purchase orders from Dataverse and emails a summary to the controllers at 08:00 every Monday, with nobody starting it by hand. Which trigger should the workflow start with?** Choose one.

- **a.** A recurrence (schedule) trigger set to run weekly on Mondays at 08:00
- **b.** A Dataverse connector event trigger that fires when a purchase order is added
- **c.** The When an agent calls the workflow trigger, invoked by a finance agent
- **d.** A manual trigger that a controller runs from the Workflows page on Monday

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ A schedule trigger starts a run at fixed times with no person or event involved, which is exactly the Monday-morning requirement.
- **b** ❌ An event trigger fires on each new row, so it would send many partial summaries through the week instead of one at 08:00 on Monday.
- **c** ❌ This trigger only fires when an agent calls the workflow during a conversation or plan, so nothing would run at 08:00 unless an agent happened to call it.
- **d** ❌ A manual (on-demand) trigger needs someone to start it, which the team explicitly wants to avoid.

**The concept.** A workflow is one trigger plus at least one action. Triggers start a run on demand, on a schedule, or in response to an event (a connector event or an agent call).

**Why this is correct.** The requirement is time-based and hands-off, so a schedule (recurrence) trigger fits. The agent-call trigger and manual trigger both depend on someone or something starting the run, and a row-added event trigger runs per record rather than once a week.

**How to reason it out**

1. Identify what should start the run: a time, a person, an event or an agent.
2. The stem fixes a time (Monday 08:00) and rules out a person.
3. Pick the schedule trigger.
4. Reject triggers that fire per event or only on request.

> **Exam tip:** Time-based and hands-off means a schedule trigger; per-record means an event trigger; on request means manual or agent call.

</details>

📖 Learn this topic: [AB-620 Copilot Studio Workflows: Triggers, AI Nodes, Human Review, Parameters and Error Handling](https://www.savemycert.com/revision/ai-agent-builder-associate/ab-620-copilot-studio-workflows-error-handling/?utm_source=github&utm_medium=readme&utm_campaign=ab-620-study-guide)

---

## Question 5

*Plan and configure agent solutions*

**A finance team's agent in Copilot Studio answers general questions about company spending. When a user asks about an expense claim above the approval threshold, the agent must follow a seven-step review procedure. The builder doesn't want that procedure in context during unrelated conversations. What should the builder add?** Choose one.

- **a.** A skill whose instructions hold the claim review procedure
- **b.** A knowledge file that documents the claim review procedure
- **c.** The claim review procedure, added to the agent's instructions
- **d.** A connector tool that reads claims from the expense system

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ A skill is a reusable, task-specific set of instructions. The orchestrator loads it only when a request matches its description, so the procedure stays out of unrelated conversations.
- **b** ❌ Knowledge is data the agent can look up and cite. It doesn't tell the agent to follow a set of steps when a certain kind of request arrives.
- **c** ❌ Agent instructions define general behavior and apply to every conversation, which is exactly what the builder wants to avoid for a procedure used in one scenario.
- **d** ❌ A tool performs actions through an external service. It could fetch the claim, but it carries no procedure for how to review it.

**The concept.** Copilot Studio separates agent components by purpose: instructions for general behavior, knowledge for data, tools for actions, and skills for reusable task-specific capabilities.

**Why this is correct.** The requirement is a procedure that applies to one kind of request only. A skill fits: its name and description are visible to the orchestrator, and its instructions are activated only when a user's request matches. Putting the procedure in the agent's instructions makes it part of every conversation. A knowledge file gives the agent facts to quote but doesn't direct its behavior, and a connector tool adds an action, not a procedure.

**How to reason it out**

1. Identify what is being added: a multi-step procedure, not data or an action.
2. Note the scope: it applies only to one kind of request.
3. Match the component: skills hold task-specific instructions that activate on demand.
4. Rule out agent instructions, which apply to every conversation.

> **Exam tip:** Behavior for every conversation goes in agent instructions; a procedure for one kind of task goes in a skill.

</details>

📖 Learn this topic: [AB-620 Copilot Studio Agent Skills: Create, Upload and Reference Tools and Connected Agents](https://www.savemycert.com/revision/ai-agent-builder-associate/ab-620-copilot-studio-agent-skills/?utm_source=github&utm_medium=readme&utm_campaign=ab-620-study-guide)

---

## Question 6

*Plan and configure agent solutions*

**A maker builds an IT procurement agent on the standard harness. It has twelve tools, and three of them have similar descriptions. After a user picks a laptop, the agent must always create the order with the tool named Create Purchase Order. What should the maker add to the agent's instructions?** Choose one.

- **a.** Paste the Create Purchase Order tool's full description into the instruction text
- **b.** Move the Create Purchase Order tool into a child agent and mention that agent by name
- **c.** Type a slash and select the Create Purchase Order tool from the menu that appears
- **d.** Add a global variable holding the tool's name and insert that variable in the text

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ The orchestrator already reads every tool's description. Repeating one description in the instructions adds text but doesn't create a reference to the tool, so similar tools stay ambiguous.
- **b** ❌ A child agent adds an extra orchestration hop and more to maintain. It doesn't solve a tool-choice problem that a direct reference already solves.
- **c** ✅ Selecting the tool from the slash (/) menu inserts an exact reference to that tool, which is the documented way to point the orchestrator at one specific tool when several look alike.
- **d** ❌ A variable inserts a value, not a tool. The orchestrator would see a piece of text, not a link to the tool it should call.

**The concept.** In standard-harness instructions, typing a slash (/) opens a menu to insert a reference to a tool, topic, agent, variable or Power Fx expression.

**Why this is correct.** When an agent has many tools with similar descriptions, Microsoft recommends naming the specific tool in the instructions by inserting it from the slash menu, for example 'create a purchase order using /Create Purchase Order'. The alternatives either repeat information the orchestrator already has (the description), insert the wrong kind of object (a variable) or add architecture the problem doesn't need (a child agent).

**How to reason it out**

1. Notice the problem: the orchestrator might pick the wrong one of several similar tools.
2. Recall that instructions can hold explicit references to configured objects.
3. Insert the tool from the slash (/) menu so the reference matches the tool exactly.

> **Exam tip:** Several similar tools and one must win: reference it in the instructions with the slash menu.

</details>

📖 Learn this topic: [AB-620: Agent Instructions, Safety, Memory and AI Models in Copilot Studio](https://www.savemycert.com/revision/ai-agent-builder-associate/ab-620-copilot-studio-agent-instructions-memory-models/?utm_source=github&utm_medium=readme&utm_campaign=ab-620-study-guide)

---

## Question 7

*Plan and configure agent solutions*

**An agent includes a connector tool that reads opportunities from the company's CRM. Sales reps may see only the opportunities the CRM already lets them see, and every update the agent makes must be recorded in the CRM under the rep's own name. How should the tool's connection authenticate?** Choose one.

- **a.** Use User authentication on the tool
- **b.** Use Agent author authentication with a CRM service account
- **c.** Use Agent author authentication and limit sharing to the sales security group
- **d.** Use Agent author authentication on the tool

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Each user connects with their own credentials, so the CRM applies that user's permissions and records changes under their name.
- **b** ❌ A shared service account has the same problem as the maker's connection: one identity for everyone, so the CRM can't apply each rep's permissions or attribute updates.
- **c** ❌ Sharing controls who can chat with the agent, not what the CRM lets each rep see. Every call would still run as the maker, and updates would carry the maker's name.
- **d** ❌ Every user would act with the maker's connection and permissions, so reps could see opportunities they aren't allowed to see and updates would appear under the maker's name.

**The concept.** A tool connection either uses each user's own credentials (User authentication) or a set of credentials the maker provides for everyone (Agent author authentication).

**Why this is correct.** Agent author authentication fits implicit or low-risk access, such as looking up a public phone number. When access must be restricted to what each user is allowed to see, or the agent acts on the user's behalf, use User authentication: the user signs in with their own connection and the target system applies their permissions and records their identity.

**How to reason it out**

1. Spot the requirement: per-user visibility and per-user attribution.
2. Recall that Agent author authentication runs every call with one shared identity.
3. Recall that User authentication makes each user connect with their own credentials.
4. Choose User authentication on the tool.

> **Exam tip:** Per-user data or actions on someone's behalf need User authentication; Agent author authentication is for low-risk, shared access.

</details>

📖 Learn this topic: [Plan a Copilot Studio Agent Solution for AB-620: Integration, Identity, Channels, Governance, Reuse and Audiences](https://www.savemycert.com/revision/ai-agent-builder-associate/ab-620-plan-copilot-studio-agent-solution/?utm_source=github&utm_medium=readme&utm_campaign=ab-620-study-guide)

---

## Question 8

*Plan and configure agent solutions*

**A maker owns a published workflow that fires each time an email arrives in a shared mailbox. During a two-day mailbox migration, the workflow must not start any new runs, but its definition and the past run history must still be there afterwards for an audit. What should the maker do?** Choose one.

- **a.** Turn off the workflow's Enabled setting, then turn it back on after the migration
- **b.** Create a copy of the workflow and keep working in the copy until the migration ends
- **c.** Change the mailbox connection to a shared account until the migration completes
- **d.** Delete the workflow and restore it later from a copy saved before the migration

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ A disabled workflow keeps its definition and run history, and its trigger stops starting new runs until it is turned back on.
- **b** ❌ Create a copy makes a separate draft that is turned off, but the original stays enabled and keeps starting runs from the mailbox.
- **c** ❌ Switching the connection account changes whose credentials the steps use; the trigger still fires on new email.
- **d** ❌ Deleting removes the workflow and its run history; a copy would be a new workflow with none of the old runs for the audit.

**The concept.** On the Workflows page, an enabled workflow's trigger is active. A disabled workflow keeps its definition and run history, but its trigger doesn't start new runs until it is turned back on.

**Why this is correct.** Turning the workflow off is the only option that both stops new runs and keeps the existing run history. Deleting loses history, a copy leaves the original running, and changing the connection account doesn't stop the trigger.

**How to reason it out**

1. List the two needs: no new runs, keep history.
2. Recall what disabling does: trigger inactive, definition and history kept.
3. Check each alternative against both needs.
4. Choose disabling the workflow.

> **Exam tip:** Disable to pause a workflow: the trigger stops, the definition and run history stay.

</details>

📖 Learn this topic: [AB-620 Copilot Studio Workflows: Triggers, AI Nodes, Human Review, Parameters and Error Handling](https://www.savemycert.com/revision/ai-agent-builder-associate/ab-620-copilot-studio-workflows-error-handling/?utm_source=github&utm_medium=readme&utm_campaign=ab-620-study-guide)

---

## Question 9

*Plan and configure agent solutions*

**A colleague in another business unit emails a builder a ZIP file. It contains a SKILL.md file, a Python script the skill runs to validate purchase order numbers, and a Word template the skill fills in. The builder wants to add this skill, with all of its files, to an agent in Copilot Studio. Which option should the builder choose in Add skill?** Choose one.

- **a.** Generate with AI
- **b.** Create from blank
- **c.** Upload a skill
- **d.** Browse skills (preview)

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Generate with AI builds a new skill from a description you give Copilot. It doesn't import a package that already exists.
- **b** ❌ Create from blank gives you name, description and instructions fields. You could paste the instructions, but the script and template would be left behind.
- **c** ✅ Upload accepts a Markdown skill file or a ZIP package with a SKILL.md file plus supporting files such as scripts and templates.
- **d** ❌ Browse skills lists skills shared with you inside Copilot Studio by admins or skill owners. A file sent by email isn't shared there.

**The concept.** An agent powered by the Microsoft Copilot harness can get a skill in three ways: upload a file or package, create one from blank, or generate one with AI. Skills shared in the organization are added through Browse skills (preview).

**Why this is correct.** The builder already has a finished skill package, and it includes supporting files the skill depends on. Upload a skill takes that ZIP as it is, validates it and adds the skill with its script and template. Create from blank would keep only the text the builder pastes in. Generate with AI starts a new skill from a description. Browse skills shows only skills that were shared through Copilot Studio, and this one arrived by email.

**How to reason it out**

1. Note what the builder has: an existing package with a script and a template.
2. Check which method keeps supporting files: only an uploaded ZIP package does.
3. Rule out Browse skills, which shows skills shared in Copilot Studio, not files sent by email.

> **Exam tip:** Have a SKILL.md file or ZIP package already? Upload it. Starting from nothing? Create from blank or generate with AI.

</details>

📖 Learn this topic: [AB-620 Copilot Studio Agent Skills: Create, Upload and Reference Tools and Connected Agents](https://www.savemycert.com/revision/ai-agent-builder-associate/ab-620-copilot-studio-agent-skills/?utm_source=github&utm_medium=readme&utm_campaign=ab-620-study-guide)

---

## Question 10

*Plan and configure agent solutions*

**An agent's instructions say: "When the user confirms the details, file the request with Submit Ticket." The tool the maker meant is named Submit IT Ticket, and the agent also has a tool named Submit HR Ticket. In testing, the agent sometimes files IT requests with the HR tool. What is the most direct fix?** Choose one.

- **a.** List the names of the agent's tools at the top of the instructions block
- **b.** Move the filing instruction into the Submit HR Ticket tool's description field
- **c.** Rewrite the Submit IT Ticket description so it repeats the instruction's words
- **d.** Replace the name in the instruction with Submit IT Ticket picked from the slash menu

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ The orchestrator already knows which tools are configured. A list adds length without fixing the mismatched name in the filing instruction.
- **b** ❌ Putting the instruction on the wrong tool's description makes the HR tool look even more relevant to IT requests.
- **c** ❌ Better descriptions help, but the instruction still names a tool that doesn't exist. Fixing the reference addresses the actual cause.
- **d** ✅ A reference inserted from the slash (/) menu uses the tool's exact name. Microsoft warns that slight differences in a tool's name in instructions can harm results.

**The concept.** Named references in instructions must match the configured object exactly; the slash menu guarantees that.

**Why this is correct.** The instruction names 'Submit Ticket', which matches neither tool exactly, so the orchestrator has to guess between two similar tools. Microsoft's guidance is to use the exact tool name and build it with the slash (/). Inserting Submit IT Ticket from the menu removes the ambiguity. Editing descriptions or listing tools can help in general, but they leave the mismatched name in place.

**How to reason it out**

1. Compare the name in the instruction with the configured tool names.
2. Recognize that 'Submit Ticket' is ambiguous between two tools.
3. Replace the hand-typed name with a slash-menu reference to the intended tool.

> **Exam tip:** Hand-typed tool names drift; slash-menu references match exactly.

</details>

📖 Learn this topic: [AB-620: Agent Instructions, Safety, Memory and AI Models in Copilot Studio](https://www.savemycert.com/revision/ai-agent-builder-associate/ab-620-copilot-studio-agent-instructions-memory-models/?utm_source=github&utm_medium=readme&utm_campaign=ab-620-study-guide)

---

## Question 11

*Integrate and extend agents in Copilot Studio*

**A company keeps about 40,000 support articles in Confluence. It wants a Copilot Studio agent to answer from those articles with citations, and it wants the same content to show up in Microsoft Search and Microsoft Copilot without building a second integration. Article permissions in Confluence must be respected. What should the team use to bring the articles to the agent?** Choose one.

- **a.** A Microsoft Power Platform connector for the articles, added as real-time knowledge
- **b.** An MCP server tool that searches the Confluence articles each time a user asks
- **c.** A Copilot Studio workflow tool that calls the Confluence search API for pages
- **d.** A Copilot connector that indexes the Confluence articles into Microsoft Graph

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Real-time knowledge calls the API per question without moving data. It grounds this one agent, but nothing is indexed for Microsoft Search or Copilot, so the reuse requirement fails.
- **b** ❌ An MCP tool would let this agent search Confluence live, but it does not make the articles available to Microsoft Search or Microsoft Copilot.
- **c** ❌ A workflow is a deterministic automation called by one agent. It neither indexes content for Microsoft 365 nor returns knowledge citations the way an indexed source does.
- **d** ✅ A Copilot connector copies and semantically indexes the articles into Microsoft Graph, honours the source access lists, and the same index serves Microsoft Search and Microsoft Copilot as well as the agent.

**The concept.** Copilot connectors (formerly Microsoft Graph connectors) index non-Microsoft content into Microsoft Graph so agents, Microsoft Search and Copilot can ground on it with citations.

**Why this is correct.** The deciding requirement is reuse: the content must serve the agent, Microsoft Search and Microsoft Copilot from one integration. Only a Copilot connector creates a shared, permission-aware index in Microsoft Graph. Real-time Power Platform knowledge, MCP tools and workflows all reach Confluence for a single agent at runtime and leave nothing for other Microsoft 365 experiences.

**How to reason it out**

1. Note the size of the content and that citations are needed.
2. Note the requirement that Microsoft Search and Copilot use the same content.
3. Pick the option that indexes the content once into Microsoft Graph.
4. Reject runtime-only integrations that serve one agent.

> **Exam tip:** Broad, searchable content reused across Microsoft 365: Copilot connector. Live lookups and actions: Power Platform connector.

</details>

📖 Learn this topic: [Extend Copilot Studio Agents with Tools, MCP, Foundry IQ and Fabric IQ: AB-620 Study Notes](https://www.savemycert.com/revision/ai-agent-builder-associate/ab-620-copilot-studio-tools-mcp-foundry-fabric-iq/?utm_source=github&utm_medium=readme&utm_campaign=ab-620-study-guide)

---

## Question 12

*Integrate and extend agents in Copilot Studio*

**A maker wants to ground an agent in ServiceNow knowledge articles. In the Add knowledge dialog, the maker searches for the ServiceNow Knowledge Copilot connector and also checks the Advanced tab, but it doesn't appear. The maker's environment has no data policy that blocks knowledge sources. What should the maker do next?** Choose one.

- **a.** Ask the Power Platform admin to move the ServiceNow connector into the Business data group
- **b.** Ask the tenant admin to deploy the ServiceNow Knowledge connector in the Microsoft 365 admin center
- **c.** Turn on tenant graph grounding with semantic search in the agent's generative AI settings
- **d.** Create a custom connector in Power Apps from the ServiceNow OpenAPI definition and add it as knowledge

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Data policy groups govern Power Platform connectors. The stem rules out a policy block, and policies do not create a Copilot connector.
- **b** ✅ Copilot connectors appear in an agent's knowledge list only after a tenant admin has set them up in the Microsoft 365 admin center, where the connector indexes the content.
- **c** ❌ Tenant graph grounding improves search over Copilot connector content that already exists. It does not make an unconfigured connector appear.
- **d** ❌ A custom connector is a Power Platform connector that calls an API. It does not create the Copilot connector index the maker wants to select.

**The concept.** Copilot connectors are configured by a tenant admin in the Microsoft 365 admin center; makers can only select connectors that already exist.

**Why this is correct.** A Copilot connector is a tenant resource: an admin creates the connection in the Microsoft 365 admin center and the content is indexed into Microsoft Graph. Until then there is nothing for Copilot Studio to list. A custom Power Platform connector is a different kind of integration, data policy groups were ruled out, and semantic search only improves results from a connector that is already there.

**How to reason it out**

1. Recall where Copilot connectors are created: the Microsoft 365 admin center.
2. Note that the stem rules out a data policy block.
3. Conclude the connector has not been deployed in the tenant yet.

> **Exam tip:** Missing Copilot connector in Add knowledge: the tenant admin must deploy it first.

</details>

📖 Learn this topic: [Extend Copilot Studio Agents with Tools, MCP, Foundry IQ and Fabric IQ: AB-620 Study Notes](https://www.savemycert.com/revision/ai-agent-builder-associate/ab-620-copilot-studio-tools-mcp-foundry-fabric-iq/?utm_source=github&utm_medium=readme&utm_campaign=ab-620-study-guide)

---

## Question 13

*Integrate and extend agents in Copilot Studio*

**An agent grounded in a Copilot connector works in the test pane. After it is published to a custom website with manual Microsoft Entra ID authentication, it answers from SharePoint but never from the connector's content. The authentication scopes are profile openid Sites.Read.All Files.Read.All. What should the maker change?** Choose one.

- **a.** Add ExternalConnection.Read.All to the Scopes field and publish again
- **b.** Add ExternalItem.Read.All to the Scopes field and publish again
- **c.** Add Directory.Read.All to the Scopes field and publish again
- **d.** Change the service provider to Generic OAuth 2 and publish again

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ ExternalConnection.Read.All reads connection settings, not the indexed items themselves. It is the near-twin permission, but the documented scope for connector knowledge is ExternalItem.Read.All.
- **b** ✅ With manual authentication, agents that use Copilot connector knowledge need the ExternalItem.Read.All scope so the signed-in user's token can read the indexed external items.
- **c** ❌ Directory.Read.All reads directory objects such as users and groups. It does not grant access to Copilot connector content.
- **d** ❌ Generic OAuth 2 is for non-Microsoft identity providers. The problem is a missing Microsoft Graph scope, not the provider type.

**The concept.** Copilot connector knowledge is queried with the user's identity, and manual Entra ID authentication must include the ExternalItem.Read.All scope.

**Why this is correct.** SharePoint works because Sites.Read.All and Files.Read.All are present. Copilot connector content is stored as external items in Microsoft Graph, and Microsoft documents that agents using it must include ExternalItem.Read.All in the manual authentication scopes. ExternalConnection.Read.All is the tempting near-twin, but it covers the connection definition, not the items users search.

**How to reason it out**

1. Notice that SharePoint works and only connector content fails.
2. Map each knowledge type to its scope: SharePoint uses Sites.Read.All and Files.Read.All.
3. Copilot connector items need ExternalItem.Read.All.
4. Remember that authentication changes take effect after publishing.

> **Exam tip:** Copilot connector knowledge with manual auth: include ExternalItem.Read.All.

</details>

📖 Learn this topic: [Extend Copilot Studio Agents with Tools, MCP, Foundry IQ and Fabric IQ: AB-620 Study Notes](https://www.savemycert.com/revision/ai-agent-builder-associate/ab-620-copilot-studio-tools-mcp-foundry-fabric-iq/?utm_source=github&utm_medium=readme&utm_campaign=ab-620-study-guide)

---

## Question 14

*Integrate and extend agents in Copilot Studio*

**An IT help agent in Microsoft Teams has a child agent that offers to open a ticket. The team wants this child agent to run on its own when an employee has stopped replying for ten minutes, not only when its description matches a message. Which option should they select for the child agent under When will this be used?** Choose one.

- **a.** The conversation changes
- **b.** The user is inactive for a while
- **c.** A custom client event occurs
- **d.** An AI-generated response is about to be sent

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ This event fires on a conversation update activity, such as a user joining a Teams conversation, not on a period of silence.
- **b** ✅ This event fires after the user hasn't interacted with the main agent for a configured time; the Inactivity duration is chosen under Additional details.
- **c** ❌ This event fires when an event activity from the client arrives, filtered by Event name; silence sends no such event.
- **d** ❌ This event fires when the main agent is about to send a generated reply, which doesn't happen while the user is silent.

**The concept.** A child agent can respond to events other than a matching message: its When will this be used? setting lists the events it intercepts.

**Why this is correct.** The default, The agent chooses - Based on description, runs the child agent when a message matches its description. To react to silence, the child agent must intercept the inactivity event, The user is inactive for a while, and the threshold is set as the Inactivity duration. The client-event, response-about-to-be-sent and conversation-update events all fire on something other than a quiet user.

**How to reason it out**

1. Note that the child agent must run without a matching message.
2. Identify the event: the user has stopped interacting for a set time.
3. Match it to The user is inactive for a while and set the Inactivity duration.
4. Reject events that fire on client events, outgoing replies or joins.

> **Exam tip:** A child agent's When will this be used? setting lets it react to events such as inactivity, not only to messages matching its description.

</details>

📖 Learn this topic: [Multi-Agent Collaboration in Copilot Studio for AB-620: Child Agents, Connected Agents and A2A](https://www.savemycert.com/revision/ai-agent-builder-associate/ab-620-copilot-studio-multi-agent-connected-child-agents/?utm_source=github&utm_medium=readme&utm_campaign=ab-620-study-guide)

---

## Question 15

*Integrate and extend agents in Copilot Studio*

**An IT agent must answer how-to questions from about 9,000 ServiceNow knowledge articles, with citations. It must also let employees check the current status of their own incidents and open new incidents from the chat. Which two components should the builder add? (Select TWO.)** Choose 2.

- **a.** A ServiceNow Power Platform connector as real-time knowledge, used to open new incidents
- **b.** A ServiceNow Copilot connector for incidents, used to open new incidents
- **c.** Exported knowledge articles uploaded to the agent as files, refreshed each month
- **d.** A ServiceNow Copilot connector for the knowledge articles, added as knowledge
- **e.** ServiceNow Power Platform connector actions for incidents, added as tools

<details>
<summary>Show answer and explanation</summary>

**Answer: d, e**

- **a** ❌ Real-time knowledge grounds answers with live data, but knowledge sources only read. Creating a record needs a tool or action.
- **b** ❌ A Copilot connector indexes content for retrieval. It is read-only and its index lags the source, so it can neither create incidents nor give up-to-the-minute status.
- **c** ❌ Uploaded files could answer how-to questions, but they go stale between refreshes and lose the source's permissions, and they do nothing for incidents.
- **d** ✅ Indexing the articles through a Copilot connector gives semantic search and citations over a large body of evergreen content.
- **e** ✅ Connector actions call ServiceNow at runtime under the user's connection, so they return live incident status and can create new incidents.

**The concept.** Many agents mix both connector types: Copilot connectors for indexed, citable knowledge and Power Platform connectors for live data and transactions.

**Why this is correct.** Two different needs are stated. Large, evergreen how-to content that needs citations fits a Copilot connector, which indexes it into Microsoft Graph and respects source permissions. Live status and creating incidents are transactions, which need Power Platform connector actions as tools. A Copilot connector cannot write, and a knowledge source (even real-time knowledge) only reads, so the two tempting variants each fail the write requirement.

**How to reason it out**

1. Split the requirements into knowledge (articles) and actions (status, create).
2. Match indexed, citable content to a Copilot connector.
3. Match live reads and writes to connector actions as tools.
4. Reject any option that tries to write through a knowledge source.

> **Exam tip:** Knowledge reads; tools act. Index the articles, call the incidents.

</details>

📖 Learn this topic: [Extend Copilot Studio Agents with Tools, MCP, Foundry IQ and Fabric IQ: AB-620 Study Notes](https://www.savemycert.com/revision/ai-agent-builder-associate/ab-620-copilot-studio-tools-mcp-foundry-fabric-iq/?utm_source=github&utm_medium=readme&utm_campaign=ab-620-study-guide)

---

## Question 16

*Test and manage agents*

**A customer service agent built on the standard harness has been live for two months. The team wants a test set made only of questions that real users asked about billing and payments, so they can track answer quality for that area apart from troubleshooting. How should the maker create the test set?** Choose one.

- **a.** Generate a quick question set from the agent's description and instructions
- **b.** Generate a full question set from the billing policy knowledge source
- **c.** Start the test set from the latest test chat conversation on the agent
- **d.** Open the billing theme on the agent's Monitor page and select Evaluate

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ A quick question set produces 10 questions from the agent's design. They are synthetic, not real user questions about billing.
- **b** ❌ Generated questions come from the documents, not from what users asked, so they don't reflect real billing conversations.
- **c** ❌ The test chat holds the maker's own questions, not the questions users asked in production.
- **d** ✅ Themes group real user questions from analytics. Evaluating a theme creates a test set from the questions users asked about that subject.

**The concept.** Test sets can be created from a quick or full generated question set, the test chat, an imported file, manual entry, or a theme from the agent's analytics.

**Why this is correct.** Only one source is built from real production questions: themes (preview) on the Monitor page group the questions users asked, and Evaluate on a theme turns them into a test set focused on that area. Generated sets come from the agent's knowledge, topics or design, and the test chat holds the maker's own questions.

**How to reason it out**

1. Notice the requirement: real user questions, one subject area.
2. Recall which creation method draws on production conversations.
3. Use Evaluate on the matching theme in the Monitor page's Themes list.

> **Exam tip:** Real user questions about one area: build the test set from a theme.

</details>

📖 Learn this topic: [Evaluate Copilot Studio Agents for AB-620: Test Sets, Test Methods, Results and Model Candidates](https://www.savemycert.com/revision/ai-agent-builder-associate/ab-620-copilot-studio-agent-evaluation-test-sets/?utm_source=github&utm_medium=readme&utm_campaign=ab-620-study-guide)

---

## Question 17

*Test and manage agents*

**An HR agent on the standard harness hasn't been published yet. The HR team suspects employees will ask about policies that the agent's knowledge sources don't cover, and wants the first evaluation to expose those information gaps. They have a list of the questions employees sent to the HR helpdesk last year. How should the maker build the test set?** Choose one.

- **a.** Create the test set from a theme in the agent's Monitor page analytics
- **b.** Generate a quick question set from the agent's description and instructions
- **c.** Import the helpdesk questions from a CSV file, with expected responses
- **d.** Generate a full question set using the agent's knowledge sources

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Themes come from production conversations. The agent isn't published, so there are no user questions to group yet.
- **b** ❌ A quick set is built from the agent's own design, so it asks about what the agent was set up to handle, not what it lacks.
- **c** ✅ Questions taken from real employee requests include subjects the knowledge doesn't cover, so the run shows where the agent has gaps.
- **d** ❌ Generating from knowledge creates questions the documents can answer. Microsoft notes this method isn't good for testing information gaps.

**The concept.** How a test set is created decides what it can reveal: generated questions mirror the agent's own content; imported questions can reach beyond it.

**Why this is correct.** Questions generated from knowledge sources are drawn from what those sources contain, which tests how the agent uses its knowledge but not where it falls short. Real questions from the helpdesk, imported as a CSV with the Question and Expected response columns, include requests the documents never mention. Themes would also be real questions, but they need production traffic that an unpublished agent doesn't have.

**How to reason it out**

1. Identify the goal: reveal what the knowledge doesn't cover.
2. Rule out sources built from the agent's own content (knowledge, design).
3. Rule out themes, which need production traffic.
4. Import the real helpdesk questions.

> **Exam tip:** Generated from knowledge tests coverage, not gaps; bring in outside questions to find gaps.

</details>

📖 Learn this topic: [Evaluate Copilot Studio Agents for AB-620: Test Sets, Test Methods, Results and Model Candidates](https://www.savemycert.com/revision/ai-agent-builder-associate/ab-620-copilot-studio-agent-evaluation-test-sets/?utm_source=github&utm_medium=readme&utm_campaign=ab-620-study-guide)

---

## Question 18

*Test and manage agents*

**A maker at Contoso builds several Copilot Studio agents in a development environment. Each new agent currently lands in the environment's default solution, so the maker has to move agents and their components by hand before every export. The maker wants new agents and components to be created in the custom solution Contoso HR Agents from now on. What should the maker do?** Choose one.

- **a.** Make the Contoso HR Agents publisher the default publisher for the environment
- **b.** Export the default solution and import it into the environment as Contoso HR Agents
- **c.** Set Contoso HR Agents as the preferred solution in the solution explorer
- **d.** Run Add required objects on each agent inside the Contoso HR Agents solution

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ The publisher controls the prefix on component names. It does not decide which solution new agents are created in.
- **b** ❌ The default solution is not the carrier for ALM work, and an export/import round trip does not change where future agents are created.
- **c** ✅ The preferred solution is where Copilot Studio creates new agents and components by default, so nothing has to be moved before export.
- **d** ❌ Add required objects pulls an agent's dependencies into a solution the agent is already in. It does not change where new agents are created, so the manual step stays.

**The concept.** Copilot Studio creates agents in the default solution unless a preferred solution is set; the preferred solution receives new agents and components automatically.

**Why this is correct.** The requirement is about where future agents land. Set preferred solution in the Copilot Studio solution explorer makes the custom solution the default target for new agents and components, which is also an ALM golden rule in Microsoft's Copilot Studio guidance. Add required objects only fixes dependencies of agents already in a solution, and the publisher sets the prefix, not the target solution.

**How to reason it out**

1. Note the symptom: new agents land in the default solution.
2. Note the requirement: future agents should land in the custom solution automatically.
3. Recall that the preferred solution decides where new components are created.
4. Reject options that fix existing agents or change only naming.

> **Exam tip:** Want new agents in your custom solution without moving them? Set it as the preferred solution.

</details>

📖 Learn this topic: [Copilot Studio ALM for AB-620: Solutions, Environment Variables and Power Platform Pipelines](https://www.savemycert.com/revision/ai-agent-builder-associate/ab-620-copilot-studio-alm-solutions-pipelines/?utm_source=github&utm_medium=readme&utm_campaign=ab-620-study-guide)

---

## Question 19

*Test and manage agents*

**A maker writes test cases in Excel to import as a single response test set in Copilot Studio. Each row holds a question and the answer the agent should give. Which first row should the saved CSV file have?** Choose one.

- **a.** Question,Expected response
- **b.** Expected response,Question
- **c.** Question,Expected response,Pass score
- **d.** Prompt,Expected answer

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ The import file needs these two headings, in this order, in the first row.
- **b** ❌ These are the right headings in the wrong order. The template puts Question first.
- **c** ❌ Pass scores are set on the test method in Copilot Studio, not in a column of the import file.
- **d** ❌ The template's headings are Question and Expected response. These names don't match it.

**The concept.** An import file for a single response test set is a .csv or .txt file whose first row is Question, Expected response.

**Why this is correct.** Microsoft's template for importing test cases has exactly two headings in order: Question, then Expected response. Expected responses are optional for the import but needed by Exact match, Text match and Meaning match. Pass scores and test methods are configured on the test set after import, not in the file.

**How to reason it out**

1. Recall the template downloaded under the import option.
2. Check the heading names and their order.
3. Leave method settings such as pass scores for the test set itself.

> **Exam tip:** Import file headings: Question, then Expected response.

</details>

📖 Learn this topic: [Evaluate Copilot Studio Agents for AB-620: Test Sets, Test Methods, Results and Model Candidates](https://www.savemycert.com/revision/ai-agent-builder-associate/ab-620-copilot-studio-agent-evaluation-test-sets/?utm_source=github&utm_medium=readme&utm_campaign=ab-620-study-guide)

---

## Question 20

*Test and manage agents*

**A developer creates a custom solution in Copilot Studio and adds an existing agent with Add existing > Agent. The agent calls two workflows as tools and reads one environment variable. The developer exports the solution and imports it into the test environment, but the import fails and the log reports missing components. What should the developer have done before exporting?** Choose one.

- **a.** Publish the agent in Copilot Studio so its tools are saved into the solution
- **b.** Set the custom solution as the preferred solution before adding the agent
- **c.** Export the solution as managed instead of unmanaged for the test import
- **d.** Select the agent in the solution and run Advanced > Add required objects

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Publishing makes the latest agent version available to users. It does not add workflows or environment variables to a solution.
- **b** ❌ The preferred solution only affects components created after it is set. The agent's existing workflows and environment variable would still be missing.
- **c** ❌ Managed or unmanaged changes how the import behaves in the target, not which components the package contains. The dependencies would still be missing.
- **d** ✅ Add required objects adds the agent's dependencies, such as its workflows and environment variables, to the solution so the import has everything it needs.

**The concept.** Adding an existing agent to a solution does not bring all of its dependencies; Add required objects does.

**Why this is correct.** The most common reason an agent import fails is a solution that lacks required components. After Add existing > Agent, the documented step is to select the agent, choose Advanced, then Add required objects, which brings in workflows, environment variables and other dependencies. Setting a preferred solution, changing the export type or publishing leave the package's contents unchanged.

**How to reason it out**

1. Read the failure: missing components on import.
2. Note which dependencies the agent has: workflows and an environment variable.
3. Recall the step that pulls dependencies into the solution.
4. Reject steps that do not change the package contents.

> **Exam tip:** Agent in a solution? Run Add required objects before you export.

</details>

📖 Learn this topic: [Copilot Studio ALM for AB-620: Solutions, Environment Variables and Power Platform Pipelines](https://www.savemycert.com/revision/ai-agent-builder-associate/ab-620-copilot-studio-alm-solutions-pipelines/?utm_source=github&utm_medium=readme&utm_campaign=ab-620-study-guide)

---

[← Back to the AB-620 study guide](README.md)
