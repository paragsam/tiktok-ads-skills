# TikTok Smart+ Best Practices Skill

This is a custom Claude Skill designed to evaluate TikTok Ads accounts and ensure that "Smart+" campaigns adhere to creative diversity best practices. 

## Features
- Instructs Claude to review Smart+ campaigns via your TikTok Ads MCP Server.
- Enforces the best practice that all ad groups within a Smart+ campaign should have strictly **more than 6 creatives**.
- Outputs actionable recommendations for ad groups that need optimization.

## How to use this in Claude Web (claude.ai)

1. **Verify your MCP Server**  
   Ensure your TikTok Ads MCP Server is correctly running and that your Claude Workspace has access to data retrieval tools like `get_campaigns`, `get_adgroups`, and `get_ads`. 
   
2. **Create a Claude Project**  
   - Go to [claude.ai](https://claude.ai) on your Pro or Team account.
   - Click on **Projects** in the left sidebar and create a new project.
   
3. **Add the Skill Instructions**  
   - Open the `SKILL.md` file located in this folder.
   - Copy the entire text.
   - Paste it straight into the **Custom Instructions** section of your new Claude Project.

4. **Run the Evaluation**  
   - Open a new chat inside that Project.
   - Prompt Claude with a command like: *"Please review our TikTok ads account for Smart+ best practices."*
   - Claude will automatically interface with your MCP tools, retrieve the live data, and generate recommendations formatted exactly as the skill demands!

## License
This project is open-source and available under the [MIT License](LICENSE).
