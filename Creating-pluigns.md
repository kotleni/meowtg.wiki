Each plugin it's a single .ts file with class that extend BasePlugin abstract class.

BasePlugin definiton for plugins:
```typescript
export default class BasePlugin {
    name: string;
    description: string;

    onLoad(): Promise<void>
    onUnload(): Promise<void>

    // External dependencies
    sessionManager: SessionManager;
    telegramClient: TelegramClient;
    commandsProcessor: CommandsProcessor;
    messagesProcessor: MessagesProcessor;
    pluginsProcessor: PluginsProcessor;
}
``` 

Example plugin: [https://github.com/kotleni/meowtg-plugins/blob/main/official/id.ts](https://github.com/kotleni/meowtg-plugins/blob/main/official/id.ts)