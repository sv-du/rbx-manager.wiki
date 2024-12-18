# Making Plugins
In order to create a plugin, you need to follow the basic command structure that is shown in every command file. The barebone file content would be the following
```ts
import Discord from 'discord.js';

import BotClient from '../../../utils/classes/BotClient';

import CommandFile from '../../../utils/interfaces/CommandFile';

const command: CommandFile = {
    run: async(interaction: Discord.CommandInteraction, client: BotClient, args: any): Promise<any> => {
        // command logic here
    },
    slashData: new Discord.SlashCommandBuilder()
    .setName("COMMAND_NAME")
    .setDescription("COMMAND_DESCRIPTION"),
    commandData: { // Additional command data. Valid fields are in the utils/interfaces/CommandData.ts file
        category: "COMMAND_CATEGORY", // Valid categories are in the utils/interfaces/CommandCategory.ts file
        isEphemeral: false,
        hasCooldown: false,
        preformGeneralVerificationChecks: false
    }
}

export default command;
```

It is recommended to use an IDE such as VSCode to get auto-complete. If you need more types/classes you may import them above

# Submitting Plugins
If you want to submit plugins for other users to use with the plugin system, make a pull request [here](https://github.com/zachariapopcorn/rbx-manager-plugins/pulls) and I will review it, and chances are I will approve it granted I can see a good use-case for it