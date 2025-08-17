Remote GitHub MCP Server 🚀

Install in VS Code(https://img.shields.io/badge/VS_Code-Install_Server-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white)(https://insiders.vscode.dev/redirect/mcp/Install Insiders(https://img.shields.io/badge/V4_Code_Insiders-Install_Server-24bfa5/style flat-square&logo=visualstudiocode&logoColor/white)(https://insiders.vscode.dev/redirect/mcp/install
Easily connect to the GitHub MCP Server using the hosted version – no local setup or runtime required.
URL:https://api.githubcopilot.com/mcp/
About
The remote GitHub MCP server is built using this repository as a library, and binding it into GitHub server infrastructure with an internal repository. You can open issues and propose changes in this repository, and we regularly update the remote server to include the latest version of this code.
The remote server has additional tools/toolsets-only-available-in-the-remote-mcp-server that are not available in the local MCP server, such as the create_pull_request_with_copilottool for invoking Copilot coding agent.
Remote MCP Toolsets
Below is a table of available toolsets for the remote GitHub MCP Server. Each toolset is provided as a distinct URL so you can mix and match to create the perfect combination of tools for your use-case. Add `/readonly` to the end of any URL to restrict the tools in the toolset to only those that enable read access. We also provide the option to use (headers) 
You can configure toolsets and readonly mode by providing HTTP headers in your server configuration.

The headers are:X-MCP-Toolsets=<toolsettoolset>
- X-MCP-Readonly/true
