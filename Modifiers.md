# How to use
Modifiers are to be used in the **joinmessage** and **leavemessage** commands, done like:
<br>`kumiko joinmessage <parameters>`
<br>`kumiko leavemessage <parameters>`

# Modifier List
All modifiers are to be surrounded with `{}`, as you will see. Here are all of the modifiers listed.

| Modifier                    | Function                                                  | Example  |
| --------------------------- | --------------------------------------------------------- | -------- |
| `user`                      | Gets the user who joined as `Name#Discrim`                | soon:tm: |
| `user.name`                 | Gets the username of the user who joined.                 | soon:tm: |
| `user.discriminator`        | Gets the discriminator of the user who joined.            | soon:tm: |
| `user.id`                   | Gets the ID of the user who joined.                       | soon:tm: |
| `user.mention`              | Gets the @ mention of the user who joined.                | soon:tm: |
| `guild`                     | Gets the guild name. Effectively the same as `guild.name` | soon:tm: |
| `guild.name`                | Gets the guild name. Effectively the same as `guild`      | soon:tm: |
| `guild.id`                  | Gets the ID of the guild.                                 | soon:tm: |
| `guild.owner`               | Gets the owner of the guild as `Name#Discrim`             | soon:tm: |
| `guild.owner.name`          | Gets the username of the guild owner.                     | soon:tm: |
| `guild.owner.discriminator` | Gets the discriminator of the guild owner.                | soon:tm: |
| `guild.owner.id`            | Gets the ID of the guild owner.                           | soon:tm: |
| `guild.owner.mention`       | Gets the @ mention of the guild owner.                    | soon:tm: |

The way a modifier should be used is as follows. This is assuming the guild is Desii's Bots Hub and the user is MrLar#8117 with the guild owner set as Desiree#3658.
```
{user}                      - MrLar#8117
{user.name}                 - MrLar
{user.discriminator}        - 8117
{user.id}                   - 132584525296435200
{user.mention}              - @MrLar#8117*
{guild}                     - Desii's Bots Hub
{guild.name}                - Desii's Bots Hub
{guild.id}                  - 315251940999299072
{guild.owner}               - Desiree#3658
{guild.owner.name}          - Desiree
{guild.owner.discriminator} - 3658
{guild.owner.id}            - 267207628965281792
{guild.owner.mention}       - @Desiree#3658*
```
\* Any field labeled with this asterisk means that this is not how exactly how it returns, as it returns an actual discord mention.