# AB-620 Study Guide: Microsoft Certified: AI Agent Builder Associate

A free, open study guide for the **Microsoft Certified: AI Agent Builder Associate (AB-620)** exam. It covers every domain and topic in the official exam guide as a checklist, lists the facts worth memorizing, and links each topic to a full lesson.

Maintained by [SaveMyCert](https://www.savemycert.com/?utm_source=github&utm_medium=readme&utm_campaign=ab-620-study-guide), where a free account opens every lesson, with [explained practice questions](https://www.savemycert.com/practice/ai-agent-builder-associate/?utm_source=github&utm_medium=readme&utm_campaign=ab-620-study-guide) every day and one free 10-question timed mock. Unlimited practice and full-length [mock exams](https://www.savemycert.com/mocks/ai-agent-builder-associate/?utm_source=github&utm_medium=readme&utm_campaign=ab-620-study-guide) are a one-time paid upgrade.

## Contents

- [Exam at a glance](#exam-at-a-glance)
- [Exam domains](#exam-domains)
- [Syllabus checklist](#syllabus-checklist)
  - [Domain 1: Plan and configure agent solutions](#domain-1-plan-and-configure-agent-solutions)
  - [Domain 2: Integrate and extend agents in Copilot Studio](#domain-2-integrate-and-extend-agents-in-copilot-studio)
  - [Domain 3: Test and manage agents](#domain-3-test-and-manage-agents)
- [How to study for AB-620](#how-to-study-for-ab-620)
- [Sample questions](sample-questions.md)
- [Free resources](#free-resources)

## Exam at a glance

| | |
|---|---|
| Exam code | AB-620 |
| Level | Associate |
| Questions | 40–60 |
| Time limit | 120 min |
| Passing score | 700 / 1000 |
| Format | Multiple choice & more |
| Exam fee | $165 (US; varies by country) |
| Valid for | 1 year (free renewal) |

Exam details change. Always confirm them in the official [Study guide for Exam AB-620: Designing and Building Integrated AI Solutions in Copilot Studio (Microsoft Learn)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ab-620) from Microsoft.

## Exam domains

| # | Domain | Weight | Topics |
|---|---|---|---|
| 1 | [Plan and configure agent solutions](#domain-1-plan-and-configure-agent-solutions) | 53% | 4 |
| 2 | [Integrate and extend agents in Copilot Studio](#domain-2-integrate-and-extend-agents-in-copilot-studio) | 21% | 2 |
| 3 | [Test and manage agents](#domain-3-test-and-manage-agents) | 26% | 2 |

That is 3 domains and 8 topics. Spend your time in proportion to the weights: the heaviest domain decides more of your score than the lightest.

Microsoft publishes each weight as a range (for example 30–35%). The figures here fall within those ranges, adjusted to add up to 100%.

## Syllabus checklist

Tick each topic off once you can explain it without notes. The "Must know" facts are the ones questions turn on. Each lesson link goes to the full lesson. Lesson overviews are open to everyone, and a free account opens the complete notes.

### Domain 1: Plan and configure agent solutions

**Weight: 53%.** Planning an agent solution (enterprise integration, identity, channels and deployment, responsible AI, security and governance, reusable components, internal or external audiences), building workflows with human-in-the-loop steps, actions, connectors, parameters and error handling, creating skills, and configuring agent instructions, safety and access, memory and AI models. Official weight range 50–55%.

- [ ] **Plan an Agent Solution**
  <br>"Plan an agent solution": Plan integration with enterprise systems; Plan identity strategy; Plan channels and deployment; Plan responsible AI strategy; Evaluate security and governance considerations; Plan reusable agent components; Design agents for internal or external audiences.
  - 📖 Lesson: [Plan a Copilot Studio Agent Solution for AB-620: Integration, Identity, Channels, Governance, Reuse and Audiences](https://www.savemycert.com/revision/ai-agent-builder-associate/ab-620-plan-copilot-studio-agent-solution/?utm_source=github&utm_medium=readme&utm_campaign=ab-620-study-guide)
  - Must know: Copilot connectors index content into Microsoft Graph for cited, permission-trimmed answers reused across Microsoft 365, and a tenant admin sets them up; Power Platform connectors call the system live and can write back.
  - Must know: No authentication is for anonymous visitors and public data; Authenticate with Microsoft covers Teams, SharePoint, Power Apps and Microsoft Copilot with no setup; only manual authentication offers Require users to sign in and User.AccessToken, and works on a custom website.
- [ ] **Create and Configure Workflows**
  <br>"Create and configure workflows": Create a workflow; Create a human-in-the-loop workflow; Configure actions and connectors; Monitor workflow runs; Add input and output parameters; Implement error handling in workflows.
  - 📖 Lesson: [AB-620 Copilot Studio Workflows: Triggers, AI Nodes, Human Review, Parameters and Error Handling](https://www.savemycert.com/revision/ai-agent-builder-associate/ab-620-copilot-studio-workflows-error-handling/?utm_source=github&utm_medium=readme&utm_campaign=ab-620-study-guide)
  - Must know: Match the trigger to what starts the work: a schedule for timed jobs, a connector event per record, When an agent calls the workflow for agent tools. Turning a workflow off keeps its definition and run history.
  - Must know: Classify routes on meaning, extract turns documents into fields (suggested from a sample, with List fields for line items), and the agent node is the only one that can use tools, knowledge and several outputs in one step.
- [ ] **Create and Manage Skills**
  <br>"Create and manage skills": Create a new skill; Upload a skill; Reference tools and connected agents from within skill instructions.
  - 📖 Lesson: [AB-620 Copilot Studio Agent Skills: Create, Upload and Reference Tools and Connected Agents](https://www.savemycert.com/revision/ai-agent-builder-associate/ab-620-copilot-studio-agent-skills/?utm_source=github&utm_medium=readme&utm_campaign=ab-620-study-guide)
  - Must know: Behaviour for every conversation goes in agent instructions; a procedure for one kind of task goes in its own skill; data to cite goes in knowledge; actions are tools.
  - Must know: Skills work only on Microsoft Copilot and Customer Conversation harness agents. In the Microsoft Copilot harness, skills replace prompt tools and hooks replace topic triggers.
- [ ] **Agent Identity, Instructions, and Behavior**
  <br>"Configure agent identity, instructions, and behavior": Reference skills, tools, and connected agents from within agent instructions; Configure safety and access settings; Enable and manage memory for user-specific context; Select and configure AI models.
  - 📖 Lesson: [AB-620: Agent Instructions, Safety, Memory and AI Models in Copilot Studio](https://www.savemycert.com/revision/ai-agent-builder-associate/ab-620-copilot-studio-agent-instructions-memory-models/?utm_source=github&utm_medium=readme&utm_campaign=ab-620-study-guide)
  - Must know: On the standard harness, insert tools, topics, agents, variables and Power Fx expressions with the slash menu so instructions use exact names; on the Microsoft Copilot harness, refer to components by name; either way only configured resources can be used.
  - Must know: Instructions can't change retrieval logic, the fallback message, Adaptive Card triggering or settings, and suppressing citations makes grounded answers disappear when ungrounded responses are off.

### Domain 2: Integrate and extend agents in Copilot Studio

**Weight: 21%.** Extending agents with Copilot connectors, MCP servers, connectors and workflows as tools, Foundry IQ and Fabric IQ, and designing multi-agent solutions in Copilot Studio, including integrating an existing Copilot Studio agent. Official weight range 20–25%.

- [ ] **Extend Agents with Tools and Enterprise Data**
  <br>"Extend agents by using tools and enterprise data": Connect to Copilot connectors; Configure MCP servers as tools; Configure connectors as tools; Configure workflows as tools; Connect to Foundry IQ; Connect to Fabric IQ.
  - 📖 Lesson: [Extend Copilot Studio Agents with Tools, MCP, Foundry IQ and Fabric IQ: AB-620 Study Notes](https://www.savemycert.com/revision/ai-agent-builder-associate/ab-620-copilot-studio-tools-mcp-foundry-fabric-iq/?utm_source=github&utm_medium=readme&utm_campaign=ab-620-study-guide)
  - Must know: Copilot connectors index external content into Microsoft Graph for permission-aware, citable reuse across Microsoft 365; a tenant admin deploys them in the Microsoft 365 admin center, and manual Entra ID authentication needs the ExternalItem.Read.All scope.
  - Must know: Power Platform connectors reach systems live; only their actions added as tools can write — knowledge sources, including real-time knowledge, only read.
- [ ] **Multi-Agent Collaboration in Copilot Studio**
  <br>"Configure multi-agent collaboration in Copilot Studio": Design multi-agent solutions in Copilot Studio; Integrate an existing Copilot Studio agent.
  - 📖 Lesson: [Multi-Agent Collaboration in Copilot Studio for AB-620: Child Agents, Connected Agents and A2A](https://www.savemycert.com/revision/ai-agent-builder-associate/ab-620-copilot-studio-multi-agent-connected-child-agents/?utm_source=github&utm_medium=readme&utm_campaign=ab-620-study-guide)
  - Must know: A child agent lives inside its main agent and shares its settings and lifecycle; a connected agent is a separate published Copilot Studio agent with its own settings (such as the model), channels, ALM and reuse.
  - Must know: Start with one agent. Split when routing precision degrades (rule of thumb: more than 30 to 40 choices, or similar descriptions) and only after rewriting descriptions; every subagent adds an orchestration hop and more to test and govern.

### Domain 3: Test and manage agents

**Weight: 26%.** Evaluating agent performance with test sets, evaluation methods, test results and AI model candidates, and application lifecycle management: solutions, adding existing agents to a solution, environment variables and Microsoft Power Platform Pipelines. Official weight range 25–30%.

- [ ] **Evaluate Agent Performance**
  <br>"Evaluate agent performance": Create a test set; Choose an evaluation method; Review test results; Evaluate AI model candidates for an agent.
  - 📖 Lesson: [Evaluate Copilot Studio Agents for AB-620: Test Sets, Test Methods, Results and Model Candidates](https://www.savemycert.com/revision/ai-agent-builder-associate/ab-620-copilot-studio-agent-evaluation-test-sets/?utm_source=github&utm_medium=readme&utm_campaign=ab-620-study-guide)
  - Must know: A single response test set holds up to 100 cases; a conversation test set holds up to 20 cases of up to 12 messages (6 question-and-answer pairs) and tests context, clarification and multi-step tasks.
  - Must know: Quick question sets generate 10 questions from the agent's design; full question sets generate from knowledge or topics and don't expose information gaps; themes need real user traffic; the test chat option reuses your latest test chat questions.
- [ ] **Application Lifecycle Management for Agents**
  <br>"Implement application lifecycle management (ALM) for agents in Copilot Studio": Create a solution; Add existing agents to a solution; Create and use environment variables; Implement and extend Pipelines in Microsoft Power Platform.
  - 📖 Lesson: [Copilot Studio ALM for AB-620: Solutions, Environment Variables and Power Platform Pipelines](https://www.savemycert.com/revision/ai-agent-builder-associate/ab-620-copilot-studio-alm-solutions-pipelines/?utm_source=github&utm_medium=readme&utm_campaign=ab-620-study-guide)
  - Must know: Build agents in a custom solution set as the preferred solution; the Default Solution can't be exported and its publisher prefix can't be changed.
  - Must know: Add existing agents with Add existing > Agent > Agent, then run Add required objects; removing an agent doesn't remove its components.

## How to study for AB-620

1. **Read the lesson for each topic** in the checklist above, starting with the heaviest domain. They are all in the [AB-620 revision notes](https://www.savemycert.com/revision/ai-agent-builder-associate/?utm_source=github&utm_medium=readme&utm_campaign=ab-620-study-guide), free with an account.
2. **Practice straight after reading.** Answer [AB-620 practice questions](https://www.savemycert.com/practice/ai-agent-builder-associate/?utm_source=github&utm_medium=readme&utm_campaign=ab-620-study-guide) on the topic you just read. Each option comes with an explanation of why it is right or wrong.
3. **Review what you got wrong**, re-read that lesson section, and tick the topic off only when you get its questions right.
4. **Take a full-length [AB-620 mock exam](https://www.savemycert.com/mocks/ai-agent-builder-associate/?utm_source=github&utm_medium=readme&utm_campaign=ab-620-study-guide)** under the real time limit (full-length mocks need Pro). Aim to pass mocks comfortably before you book.
5. **On the last day**, skim the [AB-620 cheat sheet](https://www.savemycert.com/cheat-sheet/ai-agent-builder-associate/?utm_source=github&utm_medium=readme&utm_campaign=ab-620-study-guide) instead of starting anything new.

## Sample questions

[sample-questions.md](sample-questions.md) has 20 worked AB-620 questions with the answer, why each option is right or wrong, and the reasoning steps.

## Free resources

- [Study guide for Exam AB-620: Designing and Building Integrated AI Solutions in Copilot Studio (Microsoft Learn)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ab-620): the official source (Microsoft)
- [AB-620 certification overview](https://www.savemycert.com/certifications/ai-agent-builder-associate/?utm_source=github&utm_medium=readme&utm_campaign=ab-620-study-guide)
- [AB-620 revision notes](https://www.savemycert.com/revision/ai-agent-builder-associate/?utm_source=github&utm_medium=readme&utm_campaign=ab-620-study-guide): every lesson, free with an account
- [AB-620 practice questions](https://www.savemycert.com/practice/ai-agent-builder-associate/?utm_source=github&utm_medium=readme&utm_campaign=ab-620-study-guide): with an explanation on every option
- [AB-620 mock exams](https://www.savemycert.com/mocks/ai-agent-builder-associate/?utm_source=github&utm_medium=readme&utm_campaign=ab-620-study-guide): timed; one 10-question mock is free, full-length mocks need Pro
- [AB-620 cheat sheet](https://www.savemycert.com/cheat-sheet/ai-agent-builder-associate/?utm_source=github&utm_medium=readme&utm_campaign=ab-620-study-guide): the key facts on one page
- [All certification study guides](https://github.com/savemycert/certification-study-guides)

## Contributing

Spotted an error or an out-of-date fact? [Open an issue](../../issues) with the topic and a link to the official source. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License and disclaimer

This guide is licensed under [CC BY 4.0](LICENSE). You can reuse and adapt it, including commercially, as long as you credit **SaveMyCert** with a link to https://www.savemycert.com/.

This is an independent study resource. It is not affiliated with or endorsed by Microsoft. Microsoft Certified: AI Agent Builder Associate and AB-620 are trademarks of their respective owner. Exam domains and weights are taken from the official exam guide linked above.
