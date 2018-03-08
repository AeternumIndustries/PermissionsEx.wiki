PEX provides a rich command system, allowing you to control almost every aspect of PEX from either the server console or in game.

Help plugin support is also implemented (if installed, of course). Just type `/help PermissionsEx`.

**Please note that with commands like "pex user \<user\> prefix [newprefix]", the [newprefix] value has to be enclosed in double quotes if you intend to use spaces.**

* Arguments surrounded with \<\> are required
* Arguments surrounded with [] are optional
* Arguments such as \<user\> and \<group\> are to be replaced with a user or group name.  They are not literal node names.

## Contents 

* [[Utility commands|Commands#utility-commands]]
* [[World-inheritance management|Commands#world-management]]
* [[User commands|Commands#user-commands]]
* [[User's permission management|Commands#users-permission-management]]
* [[User's group management|Commands#users-group-management]]
* [[Default groups management|Commands#default-groups-commands]]
* [[Group commands|Commands#group-commands]]
* [[Group's user management|Commands#groups-user-management]]

<h3><a name="utility-commands">Utility commands <a href="#index">(top)</a></a></h3>
<table width="100%">
<tr>
    <th width="25%">Command</td>
    <th nowrap>Permission</td>
    <th>Description</td>
</tr>
<tr>
    <td>pex</td>
    <td nowrap>permissions.manage</td>
    <td>Display help</td>
</tr>
<tr>
    <td>pex toggle debug</td>
    <td nowrap>permissions.debug</td>
    <td>Enable/disable debug mode (WARNING: This will produce **many** entries in your server.log file.  Use this only for debugging!)</td>
</tr>
<tr>
    <td>pex user &lt;user&gt; toggle debug</td>
    <td nowrap>permissions.debug.&lt;user&gt;</td>
    <td>Enable/disable debug mode on one specific user (WARNING: This can still produce **many** entries in your server.log file.  Best used immediately _before_ and _after_ a user executes an action or command.)</td>
</tr>
<tr>
     <td>pex user &lt;user&gt; check &lt;permission&gt;</td>
     <td nowrap>permissions.manage.&lt;user&gt;</td>
     <td>Checks 1 specific permission against 1 specific user</td>
</tr>
<tr>
    <td>pex reload</td>
    <td nowrap>permissions.manage.reload</td>
    <td>Reload the pex environment</td>
</tr>
<tr>
    <td>pex config &lt;node&gt; [value]</td>
    <td nowrap>permissions.manage.config</td>
    <td>Print &lt;node&gt; value from plugin configuration. Specify [value] to set a new value</td>
</tr>
<tr>
    <td>pex backend</td>
    <td nowrap>permissions.manage.backend</td>
    <td>Print the currently used backend</td>
</tr>
<tr>
    <td>pex backend &lt;backend&gt;</td>
    <td nowrap>permissions.manage.backend</td>
    <td>Change the permissions backend on-the-fly (Use with caution!)  Note that this will only change the backend on-the-fly, it will not save the change in the config file, nor will it convert anything. This is for testing only.)</td>
</tr>
<tr>
    <td>pex hierarchy</td>
    <td nowrap>permissions.manage.users</td>
    <td>Print the complete user/group hierarchy</td>
</tr>
<tr>
    <td>pex import &lt;backend&gt;</td>
    <td nowrap>permissions.manage.dump</td>
    <td>Import users/groups from selected <backend> format</td>
</tr>
<tr>
    <td>pex users cleanup &lt;group&gt; [threshold]</td>
    <td nowrap>permissions.manage.users.cleanup</td>
    <td>Remove "dead" users from the file. [threshold] is in days and defaults to 30</td>
</tr>
</table>

<h3><a name="world-management"></a>World Inheritance Management  <a href="#index">(top)</a></h3>
<table width="100%">
<tr>
    <th width="25%">Command</td>
    <th nowrap>Permission</td>
    <th>Description</td>
</tr>
<tr>
    <td>pex worlds</td>
    <td nowrap>permissions.manage.worlds</td>
    <td>Print the worlds PEX and the server know of</td>
</tr>
<tr>
    <td>pex world &lt;world&gt;</td>
    <td nowrap>permissions.manage.worlds</td>
    <td>Print the &lt;world&gt; inheritance info</td>
</tr>
<tr>
    <td>pex world &lt;world&gt; inherit &lt;parentWorlds&gt;</td>
    <td nowrap>permissions.manage.worlds.inheritance</td>
    <td>Set the parent worlds for &lt;world&gt;. &lt;parentWorlds&gt; can be just one world, or a comma-separated list of worlds.</td>
</tr>
</table>

<h3><a name="user-commands"></a>User commands <a href="#index">(top)</a></h3>
<table width="100%">
<tr>
    <th width="25%">Command</td>
    <th nowrap>Permission</td>
    <th>Description</td>
</tr>
<tr>
    <td>pex users list</td>
    <td nowrap>permissions.manage.users</td>
    <td>List all users defined in the permissions file</td>
</tr>
<tr>
    <td>pex users</td>
    <td nowrap>permissions.manage.users</td>
    <td>List all users defined in the permissions file (alias to <code>users list</code>)</td>
</tr>
<tr>
    <td>pex user</td>
    <td nowrap>permissions.manage.users</td>
    <td>List all users defined in the permissions file (alias to <code>users</code>)</td>
</tr>
</table>

<h3><a name="users-permission-management"></a>User's permission management <a href="#index">(top)</a></h3>
<table width="100%">
<tr>
    <th width="25%">Command</td>
    <th nowrap>Permission</td>
    <th>Description</td>
</tr>
<tr>
    <td>pex user</td>
    <td nowrap>permissions.manage.users</td>
    <td>List the registered users</td>
</tr>
<tr>
    <td>pex user &lt;user&gt;</td>
    <td nowrap>permissions.manage.users.permissions.&lt;user&gt;</td>
    <td>List the permissions for &lt;user&gt;  (alias  to <code>user &lt;user&gt; list</code>)</td>
</tr>
<tr>
    <td>pex user &lt;user&gt; prefix [newprefix]</td>
    <td nowrap>permissions.manage.users.prefix.&lt;user&gt;</td>
    <td>Get or set the prefix for &lt;user&gt;</td>
</tr>
<tr>
    <td>pex user &lt;user&gt; suffix [newsuffix]</td>
    <td nowrap>permissions.manage.users.suffix.&lt;user&gt;</td>
    <td>Get or set the suffix for &lt;user&gt;</td>
</tr>
<tr>
    <td>pex user &lt;user&gt; delete</td>
    <td nowrap>permissions.manage.users.&lt;user&gt;</td>
    <td>Remove &lt;user&gt; from the permissions file</td>
</tr>
<tr>
    <td>pex user &lt;user&gt; list [world]</td>
    <td nowrap>permissions.manage.users.permissions.&lt;user&gt;</td>
    <td>List the permissions for &lt;user&gt; .  Shows the permissions assigned to the user directly as well as those assigned via the group the user is a member of.<br>
Specify [world] to list the users permission for a single world</td>
</tr>
<tr>
    <td>pex user &lt;user&gt; add &lt;permission&gt; [world]</td>
    <td nowrap>permissions.manage.users.permissions.&lt;user&gt;</td>
    <td>Add &lt;permission&gt; to &lt;user&gt;. Specify [world] to grant/deny permission only in [world]</td>
</tr>
<tr>
    <td>pex user &lt;user&gt; remove &lt;permission&gt; [world]</td>
    <td nowrap>permissions.manage.users.permissions.&lt;user&gt;</td>
    <td>Remove &lt;permission&gt; from &lt;user&gt;. Specify [world] to remove permission only from [world]</td>
</tr>
<tr>
    <td>pex user &lt;user&gt; timed add &lt;permission&gt; &lt;lifetime in seconds&gt; [world]</td>
    <td nowrap>permissions.manage.users.permissions.timed.&lt;user&gt;</td>
    <td>Add timed &lt;permission&gt; to &lt;user&gt; for &lt;lifetime in seconds&gt; in [world]<code></td>
</tr>
<tr>
    <td>pex user &lt;user&gt; timed remove &lt;permission&gt; &lt;lifetime in seconds&gt; [world]</td>
    <td nowrap>permissions.manage.users.permissions.timed.&lt;user&gt;</td>
    <td>Remove timed &lt;permission&gt; from &lt;user&gt; for &lt;lifetime in seconds&gt; in [world]</td>
</tr>
<tr>
    <td>pex user &lt;user&gt; set &lt;option&gt; &lt;value&gt; [world]</td>
    <td nowrap>permissions.manage.users.permissions.&lt;user&gt;</td>
    <td>Set &lt;option&gt; to &lt;value&gt;. Set value to "" (two double-quotes) if you want to remove the &lt;option&gt;. Specify [world] to set &lt;option&gt; only in [world]</td>
</tr>
</table>

<h3><a name="users-group-management"></a>User's group management <a href="#index">(top)</a></h3>
<table width="100%">
<tr>
    <th width="25%">Command</td>
    <th nowrap>Permission</td>
    <th>Description</td>
</tr>
<tr>
    <td>pex user &lt;user&gt; group list</td>
    <td nowrap>permissions.manage.membership.&lt;user&gt;</td>
    <td>List all groups the &lt;user&gt; is currently in</td>
</tr>
<tr>
    <td>pex user &lt;user&gt; group add &lt;group&gt; [world] [lifetime]</td>
    <td nowrap>permissions.manage.membership.&lt;group&gt;</td>
    <td>Add &lt;user&gt; to &lt;group&gt;. Optional param <code>lifetime</code> (in seconds) is used to make timed membership. You can replace world by '*' if the group of the user is applied for all worlds and you want applied a lifetime.</td>
</tr>
<tr>
    <td>pex user &lt;user&gt; group set &lt;group&gt; [world]</td>
    <td nowrap>permissions.manage.membership.&lt;group&gt;</td>
    <td>Set &lt;user&gt; group to &lt;group&gt;.  Note that this command removes the user from any other groups they are a member of.</td>
</tr>
<tr>
    <td>pex user &lt;user&gt; group remove &lt;group&gt; [world]</td>
    <td nowrap>permissions.manage.membership.&lt;group&gt;</td>
    <td>Remove &lt;user&gt; from &lt;group&gt;</td>
</tr>
</table>

<h3><a name="default-groups-commands"></a>Default groups management <a href="#index">(top)</a></h3>
<table width="100%">
<tr>
    <th width="25%">Command</td>
    <th nowrap>Permission</td>
    <th>Description</td>
</tr>
<tr>
    <td>pex default group [world]</td>
    <td nowrap>permissions.manage.groups.inheritance</td>
    <td>Print the default groups for specified world.  If [world] is not specified, it will apply to the global config.</td>
</tr>
<tr>
    <td>pex set default group &lt;group&gt; &lt;value&gt; [world]</td>
    <td nowrap>permissions.manage.groups.inheritance</td>
    <td>Set the default flag of &lt;group&gt; in [world]. Any number of groups can have this flag set. If [world] is not specified, it will apply to the global config. &lt;value&gt; is boolean 'true' or 'false'.</td>
</tr>
</table>

<h3><a name="group-commands"></a>Group commands <a href="#index">(top)</a></h3>
<table width="100%">
<tr>
    <th width="25%">Command</td>
    <th nowrap>Permission</td>
    <th>Description</td>
</tr>
<tr>
    <td>pex group</td>
    <td nowrap>permissions.manage.groups.list</td>
    <td>List all registered groups (alias to <code>groups list</code>)</td>
</tr>
<tr>
    <td>pex groups</td>
    <td nowrap>permissions.manage.groups.list</td>
    <td>List all registered groups (alias to <code>groups list</code>)</td>
</tr>
<tr>
    <td>pex groups list</td>
    <td nowrap>permissions.manage.groups.list</td>
    <td>List all registered groups</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; prefix [newprefix]</td>
    <td nowrap>permissions.manage.groups.prefix.&lt;group&gt;</td>
    <td>Get or set the prefix for &lt;group&gt; </td>
</tr>
<tr>
    <td>pex group &lt;group&gt; suffix [newsuffix]</td>
    <td nowrap>permissions.manage.groups.suffix.&lt;group&gt;</td>
    <td>Get or set the suffix for &lt;group&gt;</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; create [parents]</td>
    <td nowrap>permissions.manage.groups.create.&lt;group&gt;</td>
    <td>Create &lt;group&gt;. Specify [parents] to set the groups it inherits from</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; delete</td>
    <td nowrap>permissions.manage.groups.remove.&lt;group&gt;</td>
    <td>Remove &lt;group&gt;</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; parents list</td>
    <td nowrap>permissions.manage.groups.inheritance.&lt;group&gt;</td>
    <td>List the parents for &lt;group&gt;</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; parents set &lt;parents&gt;</td>
    <td nowrap>permissions.manage.groups.inheritance.&lt;group&gt;</td>
    <td>Set the parent(s) for &lt;group&gt; (single or comma-separated list)</td>
</tr>
<tr>
    <td>pex group &lt;group&gt;</td>
    <td nowrap>permissions.manage.groups.permissions.&lt;group&gt;</td>
    <td>List all &lt;group&gt; permissions (alias to <code>group &lt;group&gt; list</code>)</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; list [world]</td>
    <td nowrap>permissions.manage.groups.permissions.&lt;group&gt;</td>
    <td>List all permissions for &lt;group&gt;. Specify [world] to list the group's permissions for [world]</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; add &lt;permission&gt; [world]</td>
    <td nowrap>permissions.manage.groups.permissions.&lt;group&gt;</td>
    <td>Add &lt;permission&gt; to &lt;group&gt;</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; remove &lt;permission&gt; [world]</td>
    <td nowrap>permissions.manage.groups.permissions.&lt;group&gt;</td>
    <td>Remove &lt;permission&gt; from &lt;group&gt;. Specify [world] if this permission should be removed only in [world]</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; timed add &lt;permission&gt; [lifetime] [world]</td>
    <td nowrap>permissions.manage.groups.permissions.timed.&lt;group&gt;</td>
    <td>Add timed &lt;permission&gt; to &lt;group&gt; with [lifetime] in [world]</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; timed remove &lt;permission&gt; [world]</td>
    <td nowrap>permissions.manage.groups.permissions.timed.&lt;group&gt;</td>
    <td>Remove timed &lt;permission&gt; for &lt;group&gt; in [world]</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; set &lt;option&gt; &lt;value&gt; [world]</td>
    <td nowrap>permissions.manage.groups.permissions.&lt;group&gt;</td>
    <td>Set &lt;option&gt; &lt;value&gt; for &lt;group&gt;. Set value to "" (two double-quotes) if you want to remove the &lt;option&gt;. Specify [world] if the option should be set only in [world]</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; weight [weight]</td>
    <td nowrap>permissions.manage.groups.weight.&lt;group&gt;</td>
    <td>Prints the weight value of &lt;group&gt; in 'calories' where a lower value has _more_ priority than a group with a higher value.  i.e., 1 has more priority than 2, 2 more than 3, etc.  If [weight] is defined when using this command, sets the weight value of &lt;group&gt; to [weight].</td>
</tr>
</table>

<h3><a name="groups-user-management"></a>Group's user management <a href="#index">(top)</a></h3>
<table width="100%">
<tr>
    <th width="25%">Command</td>
    <th nowrap>Permission</td>
    <th>Description</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; users</td>
    <td nowrap>permissions.manage.membership.&lt;group&gt;</td>
    <td>List all users in &lt;group&gt;</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; user add &lt;user&gt;</td>
    <td nowrap>permissions.manage.membership.&lt;group&gt;</td>
    <td>Add &lt;user&gt; to &lt;group&gt; (single or comma-separated list)</td>
</tr>
<tr>
    <td>pex group &lt;group&gt; user remove &lt;user&gt;</td>
    <td nowrap>permissions.manage.membership.&lt;group&gt;</td>
    <td>Remove &lt;user&gt; from &lt;group&gt; (single or comma-separated list)</td>
</tr>
<tr>
    <td>pex promote &lt;user&gt; &lt;ladder&gt;</td>
    <td nowrap>permissions.user.promote.&lt;ladder&gt;</td>
    <td>Promote &lt;user&gt; on &lt;ladder&gt;. If &lt;ladder&gt; is not specified, the default ladder (named default) will be used.</td>
</tr>
<tr>
    <td>pex demote &lt;user&gt; &lt;ladder&gt; </td>
    <td nowrap>permissions.user.demote.&lt;ladder&gt;</td>
    <td>Demote &lt;user&gt; on &lt;ladder&gt;. If &lt;ladder&gt; is not specified, the default ladder (named default) will be used.</td>
</tr>
</table><table width="100%">
<tr>
    <td>Previous: [[Ranks (Promotion and Demotion)]], Next: [[Integrating with PEX]]</td>
</tr>
</table>