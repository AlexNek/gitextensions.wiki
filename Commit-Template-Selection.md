# Commit Template Selection

The **Commit Template Selection** feature allows users to customize how comment lines are handled in commit messages. This feature provides flexibility in choosing the comment string format that best fits your workflow or team standards.

## Overview

Different Git configurations and workflows may use different comment prefixes for commit messages. This feature enables Git Extensions to adapt to various commit template standards by allowing users to select from predefined comment strategies or configure it to read from Git's configuration.

## Available Comment Strategies

### 1. Default
- **Comment String**: `#`
- **Description**: Uses the standard Git Extensions default behavior with a hardcoded `#` comment prefix
- **Best For**: Users who prefer the traditional Git Extensions behavior

### 2. Default Comment with Space
- **Comment String**: `# ` (with trailing space)
- **Description**: Extends the default behavior with a space after the comment character
- **Best For**: Users who prefer more readable comment lines with proper spacing

### 3. Git Config
- **Comment String**: Reads from Git configuration (`core.commentChar`)
- **Description**: Dynamically reads the comment character from your Git configuration, falling back to `#` if not configured
- **Best For**: Users who want Git Extensions to respect their existing Git configuration and maintain consistency across different Git tools

## Configuration

To configure the comment template selection:

1. **Access Settings**:
   - Open Git Extensions
   - Navigate to `Settings` → `Git Extensions` → `Commit Dialog`

2. **Select Comment Strategy**:
   - Locate the **"Comment Strategy"** dropdown in the commit dialog settings
   - Choose your preferred strategy from the available options
   - The description below the dropdown will update to show details about the selected strategy

3. **Apply Settings**:
   - Click `OK` to save your selection
   - The chosen strategy will be used for all future commit messages

## How It Works
## How to Select Commit Templates

Git Extensions provides multiple ways to select and manage commit templates, giving you flexibility in how you structure your commit messages.

### Method 1: Using Git Configuration (Recommended)

**Set a global commit template:**
```bash
git config --global commit.template ~/.git_commit_msg.txt
```

**Set a repository-specific commit template:**
```bash
git config commit.template .git_commit_msg.txt
```

**How it works:**
1. Git Extensions automatically detects the `commit.template` setting from your Git configuration
2. When you open the commit dialog, Git Extensions loads the template from the specified file
3. The template content appears in the commit message box, with comment lines (starting with the selected comment character) automatically filtered out during commit

**Advantages:**
- Standard Git workflow that works across all Git clients
- Supports both global and repository-specific templates
- Easy to manage with standard Git commands
- No additional Git Extensions configuration required

### Method 2: Using Git Extensions Commit Template Settings

**Access the settings:**
1. Open Git Extensions
2. Go to `Settings` → `Git Extensions` → `Commit Dialog`
3. Look for the commit template section

![image](images/GE_CommitTemplate1.jpg)
![image](images/GE_CommitTemplate2.jpg)
**Features available:**
- **Registered Templates**: Templates provided by Git Extensions plugins
- **Custom Templates**: User-defined templates stored in Git Extensions settings
- **Conventional Commits**: Built-in support for conventional commit format with type prefixes (feat, fix, docs, etc.)

**How to use:**
1. In the commit dialog, click the **"Commit &templates"** dropdown menu
2. Select from available templates:
   - **Registered templates** from plugins
   - **Custom templates** you've created
   - **Conventional Commits** with preset types (feat, fix, chore, etc.)
3. The selected template will populate the commit message box

**Advantages:**
- Rich integration with Git Extensions interface
- Support for plugin-provided templates
- Built-in conventional commits support
- Easy template management through GUI

### Method 3: Direct File Reference in Git Config

**Set template path directly:**
1. Open Git Extensions settings
2. Go to `Settings` → `Git` → `Config`
3. In the "Path to commit template" field, enter the path to your template file
4. Save settings
![image](images/GE_GitConfig.jpg)
**How it works:**
- Git Extensions reads the `commit.template` setting from Git configuration
- The specified file is loaded as the commit template
- Template comments are handled according to your selected comment strategy

**Template file example:**
```
# Conventional Commit Template
# Type: feat, fix, docs, style, refactor, test, chore
# Format: <type>(<scope>): <subject>
#
# Example: feat(auth): add user login functionality
#
# Breaking changes: Add "!" after type or add "BREAKING CHANGE:" in footer
```

**Advantages:**
- Direct file path specification
- Works with any text file
- Can reference templates in any location
- Integrates with Git Extensions settings UI

### Method 4: Plugin-Provided Templates

**How plugins provide templates:**
- Some Git Extensions plugins register their own commit templates
- These appear in the "Commit &templates" dropdown under "Registered Templates"
- Plugins can provide context-aware templates based on your project type

**Examples of plugin templates:**
- **Conventional Commits** plugin provides standardized templates
- **Project-specific** plugins might provide templates with company branding
- **Framework-specific** plugins (like those for specific languages/frameworks) provide relevant templates

**How to use:**
1. Install relevant plugins that provide commit templates
2. Open the commit dialog
3. Check the "Commit &templates" dropdown for plugin-provided options
4. Select the template that fits your project needs

**Advantages:**
- Context-aware templates based on project type
- Community-contributed templates
- Integration with development frameworks
- Custom templates from organizational plugins

## Choosing the Right Method

### Use Method 1 (Git Config) when:
- You want standard Git compatibility
- You manage templates with Git commands
- You work across multiple Git clients
- You prefer command-line configuration

### Use Method 2 (Git Extensions Settings) when:
- You prefer GUI-based configuration
- You want rich template management
- You use conventional commits
- You like having template options in dropdown menus

### Use Method 3 (Direct File Reference) when:
- You have specific template files in particular locations
- You want to maintain templates outside of Git config
- You need precise control over template file paths
- You have organization-specific template locations

### Use Method 4 (Plugin Templates) when:
- You're working with specific frameworks or languages
- You want community-curated templates
- You need context-aware suggestions
- You want specialized templates for your project type

## Template Best Practices

### 1. Keep Templates Short
- Templates should provide guidance, not extensive instructions
- Focus on key elements like commit type, scope, and format
- Include brief examples of good commit messages

### 2. Use Meaningful Comment Lines
- Start comment lines with your selected comment character
- Use comments to explain template sections
- Avoid including comments in the final commit message

### 3. Include Examples
- Provide real examples of good commit messages
- Show both simple and complex cases
- Include examples of breaking changes when relevant

### 4. Make Templates Project-Specific
- Adapt templates to your project's needs
- Include project-specific commit types
- Reference internal tools or processes when relevant

### 5. Regular Maintenance
- Review and update templates periodically
- Get team feedback on template effectiveness
- Adapt templates as your project evolves

## Example Template Files

### Basic Template
```
# Add a brief description of your changes
# 
# Why: Explain the motivation for the change
# What: Describe the specific changes made
```

### Conventional Commits Template
```
# <type>(<scope>): <subject>
#
# <body>
#
# <footer>
#
# Types: feat, fix, docs, style, refactor, test, chore
# Scope: optional, describes the affected area
# Footer: optional, for breaking changes or issue references
```

### Detailed Template
```
# [Optional scope]: Brief description
#
# Longer description of the change and its motivation.
# Explain what problem this solves and why it was needed.
#
# Fixes #123 (if applicable)
# BREAKING CHANGE: description (if applicable)
```

## Configuration

The selected comment strategy affects how Git Extensions handles comment lines in commit messages:

- **Template Comments**: When using commit templates, lines starting with the selected comment character are treated as comments and excluded from the final commit message
- **Message Formatting**: The strategy influences how commit messages are formatted and processed
- **Consistency**: Ensures that comment handling is consistent with your project's standards

## Technical Details

### Strategy Implementation
- The feature uses a strategy pattern implementation
- Each strategy implements the `ICommentStrategy` interface
- Strategies are managed by the `CommentStrategyFactory` class
- The selected strategy ID is stored in `AppSettings.CommentStrategyId`

### File Processing
- The `CommitMessageManager` class uses the selected strategy when formatting commit messages
- Template comments (lines starting with the comment character) are automatically filtered out
- This ensures clean commit messages without unwanted template artifacts

## Benefits

1. **Flexibility**: Choose the comment format that works best for your workflow
2. **Team Consistency**: Align Git Extensions behavior with team standards
3. **Configuration Integration**: Respect existing Git configurations
4. **Backward Compatibility**: Maintains support for existing workflows
5. **Extensibility**: Easy to add new comment strategies in the future

## Example Usage

### Scenario 1: Team Standard Compliance
If your team uses `# ` (with space) for comment lines in commit templates:
1. Select "Default comment with space" strategy
2. Commit templates will now properly handle your team's comment format
3. Template comments will be correctly excluded from commits

## Comment Strategy Configuration

To configure the comment template selection specifically (how comment lines are handled):

1. **Access Settings**:
   - Open Git Extensions
   - Navigate to `Settings` → `Git Extensions` → `Commit Dialog`

2. **Select Comment Strategy**:
   - Locate the **"Comment Strategy"** dropdown in the commit dialog settings
   - Choose your preferred strategy from the available options:
     - **Default**: Uses `#` (traditional Git Extensions behavior)
     - **Default comment with space**: Uses `# ` (with trailing space for better readability)
     - **Git Config**: Reads comment character from Git configuration
   - The description below the dropdown will update to show details about the selected strategy

3. **Apply Settings**:
   - Click `OK` to save your selection
   - The chosen strategy will be used for all future commit messages
   - This setting affects how comment lines in templates are filtered out during commits

### Understanding Comment Strategies

The comment strategy determines how Git Extensions handles comment lines in commit templates:

- **Template Comments**: Lines starting with the comment character are treated as comments and excluded from the final commit message
- **Message Formatting**: The strategy influences how commit messages are formatted and processed
- **Consistency**: Ensures that comment handling is consistent with your project's standards

**Example with Default strategy (`#`):**
```
# This is a comment line (will be excluded)
# Another comment (will be excluded)
feat: Add new feature (will be included)
```

**Example with Default with space strategy (`# `):**
```
# This is a comment line (will be excluded)
# Another comment (will be excluded)
feat: Add new feature (will be included)
```

### Integration with Git Configuration

When using the "Git Config" strategy, Git Extensions will:
1. Read the `core.commentChar` setting from your Git configuration
2. Fall back to `#` if no custom comment character is configured
3. Respect changes made to Git configuration across all Git tools

**Set custom comment character in Git:**
```bash
git config core.commentChar ";"
```

This allows you to use different comment characters like `;`, `//`, or `%` in your commit templates, which can be useful for specific project requirements or team preferences.
### Scenario 2: Git Configuration Alignment
If you've configured Git to use a different comment character:
1. Select "Git Config" strategy
2. Git Extensions will automatically use your configured comment character
3. Maintains consistency across all Git tools you use

### Scenario 3: Traditional Git Extensions
If you prefer the original Git Extensions behavior:
1. Select "Default" strategy
2. Continue using the familiar `#` comment format
3. No changes to your existing workflow

## Related Features

- **Commit Templates**: Works seamlessly with Git Extensions' commit template functionality
- **Commit Dialog Settings**: Part of the comprehensive commit dialog configuration options
- **Git Configuration**: Integration with standard Git configuration settings

## Troubleshooting

### Issue: Comment strategy not working as expected
- Verify the strategy selection in commit dialog settings
- Check that your commit templates use the correct comment character
- Ensure the "Git Config" strategy is selected if you want to use Git configuration

### Issue: Template comments appearing in commits
- Confirm the correct comment strategy is selected
- Verify your template uses the same comment character as the selected strategy
- Check that the comment character appears at the start of comment lines

## Future Enhancements

The strategy pattern implementation makes it easy to add new comment strategies in the future, such as:
- Custom user-defined comment characters
- Project-specific comment strategies
- Integration with external template systems
- Advanced comment filtering options