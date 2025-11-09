# Discord-UX Overview

## What Discord-UX Is

**Discord-UX (dux)** is a declarative UI framework for Discord bots that separates UI from logic, making it dramatically easier to build modern Discord interfaces with buttons, modals, select menus, and complex component layouts.

**Core Mission:** Make building Discord bot UIs feel like building web UIs - declarative, component-based, and maintainable.

## The Problem It Solves

Discord bot UIs have gotten complex:
- ❌ Gone are simple reaction menus and embeds
- ✅ Now: buttons, modals, select menus, text inputs, layouts, containers, separators
- 😫 Managing UI flows, state, and component interactions with raw discord.js is painful
- 😫 Especially for frontend/UX designers who think in components and layouts

## Core Architecture

### 1. **`.dux` Files - Declarative UI Templates**

HTML-like syntax with Handlebars for dynamic content:

```html
<!-- feedback-modal.dux -->
<Modal title="Submit Feedback" customId="feedback-{{userId}}">
  
  <Embed 
    title="We'd love your feedback!" 
    color="{{themeColor}}">
    
    {{#if user.isPremium}}
      <Field name="Premium Member" value="Thank you! ✨" />
    {{/if}}
  </Embed>
  
  <Row>
    <TextInput
      customId="feedback-text"
      label="Your Feedback"
      style="paragraph"
      placeholder="Tell us what you think..."
      required />
  </Row>
  
  <Row>
    <SelectMenu customId="category" placeholder="Select a category">
      {{#each categories}}
        <Option label="{{this.label}}" value="{{this.value}}" emoji="{{this.emoji}}" />
      {{/each}}
    </SelectMenu>
  </Row>
  
  <Row>
    <Button customId="submit" style="primary" (click)="handleSubmit">
      Submit Feedback
    </Button>
    <Button customId="cancel" style="secondary" (click)="handleCancel">
      Cancel
    </Button>
  </Row>
  
</Modal>
```

### 2. **Component Logic Files - TypeScript**

Clean separation of concerns:

```typescript
// feedback-modal.ts
import { Component, State } from 'discord-ux';

@Component({
  template: './feedback-modal.dux'
})
export class FeedbackModal {
  // Props passed from parent
  props: { userId: string; user: User };
  
  // Component state
  @State() themeColor = '#5865F2';
  @State() categories = [
    { label: 'Bug Report', value: 'bug', emoji: '🐛' },
    { label: 'Feature Request', value: 'feature', emoji: '💡' }
  ];
  
  // Lifecycle
  async onInit() {
    if (this.props.user.isPremium) {
      this.themeColor = '#f1c40f';
    }
  }
  
  // Event handlers
  async handleSubmit(interaction: ModalSubmitInteraction) {
    const feedback = interaction.fields.getTextInputValue('feedback-text');
    const category = interaction.fields.getTextInputValue('category');
    await this.saveFeedback(feedback, category);
    await interaction.reply({
      content: 'Thank you for your feedback!',
      ephemeral: true
    });
  }
  
  async handleCancel(interaction: ButtonInteraction) {
    await interaction.update({ components: [] });
  }
}
```

## Key Features

### 1. **Template Syntax**
- Handlebars-style variables: `{{userName}}`
- Conditionals: `{{#if condition}}...{{/if}}`
- Loops: `{{#each items}}...{{/each}}`
- Event binding: `(click)="methodName"`
- Property binding: `disabled="{{isLoading}}"`

### 2. **State Management**
- `@State()` decorator for reactive properties
- Optional persistence via adapters (memory, Redis, database)
- Automatic re-rendering on state changes
- Per-user, per-guild, or global scopes

### 3. **Component System**
- Reusable, composable UI components
- Props for passing data
- Lifecycle hooks (`onInit`, `onDestroy`)
- Event handlers for interactions

### 4. **Persistent UI Components**
State adapters enable:
- Pagination that survives bot restarts
- Multi-step wizards that remember progress
- Persistent settings panels
- Shopping carts / selection state
- Stateful dashboards

## Philosophy: Flexible Rigidity

### Rigid Structure (Convention)
```
my-bot/
├── discord-ux.json          # Optional config
├── src/
│   └── components/          # .dux + .ts files
│       ├── feedback-modal/
│       │   ├── feedback-modal.dux
│       │   └── feedback-modal.ts
│       └── settings-panel/
│           ├── settings-panel.dux
│           └── settings-panel.ts
```

### Flexible Config (`discord-ux.json`)
```json
{
  "paths": {
    "components": "./src/components"
  },
  "parser": {
    "extension": ".dux",
    "customHelpers": "./helpers"
  },
  "state": {
    "adapter": "redis",
    "redis": { "url": "${REDIS_URL}" }
  }
}
```

## What Discord-UX Is NOT

❌ **Not a bot framework** - No command handlers, no event system  
❌ **Not a discord.js replacement** - Works WITH discord.js (or alternatives)  
❌ **Not opinionated about bot structure** - Just handles UI layer  

## What Discord-UX IS

✅ **UI layer only** - Components, templates, state for UI  
✅ **Companion to discord.js** - Plugs into your existing bot  
✅ **Declarative** - Describe what you want, not how  
✅ **Component-based** - Reusable, composable patterns  
✅ **Framework agnostic** - Works with any bot setup  
✅ **Progressive** - Use what helps, ignore the rest  

## Integration Utilities (Helpers, Not Replacements)

### Optional Helpers Provided:
1. **Interaction Router** - Route interactions to components
2. **Flow System** - Multi-step wizards and flows
3. **Common Patterns** - Pagination, confirm dialogs, form builders
4. **Framework Adapters** - Easy integration with Sapphire, Commando, etc.

### Usage Example:
```typescript
// Your bot setup (you're in control)
import { Client } from 'discord.js';
import { FeedbackModal } from './components/feedback-modal';

const client = new Client({ /* your setup */ });

// Use Discord-UX just for rendering
client.on('interactionCreate', async (interaction) => {
  if (interaction.commandName === 'feedback') {
    const modal = new FeedbackModal({
      userId: interaction.user.id,
      user: await getUserData(interaction.user.id)
    });
    
    await modal.show(interaction);
  }
});
```

## Core Value Propositions

1. **For Frontend/UX Designers:** Familiar HTML-like syntax, visual component structure
2. **For Bot Developers:** Less boilerplate, cleaner code, easier maintenance
3. **For Teams:** Clear separation of UI and logic, easier collaboration
4. **For Complex Bots:** Persistent state, multi-step flows, reusable patterns

## Technical Design Principles

✅ **Convention over Configuration** - Works with zero config, customizable when needed  
✅ **Escape Hatches Everywhere** - Never trap users in abstractions  
✅ **Modular Core** - Use just the parser, or the full framework  
✅ **Type-Safe** - Full TypeScript support  
✅ **Adapter Pattern** - Swap implementations (state, parser, renderer)  
✅ **Plugin Architecture** - Extend without bloating core  

## Success Criteria

Discord-UX succeeds when:
- Building a modal takes 5 minutes, not 50
- UI changes don't require touching logic
- Components are reusable across projects
- Frontend devs can contribute to Discord bots
- Complex UI flows feel manageable

---

**TL;DR:** Discord-UX is React/Angular for Discord bots - a declarative, component-based UI framework with `.dux` template files and TypeScript logic files, focused purely on making Discord UI development not painful.