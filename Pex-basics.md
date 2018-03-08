PermissionsEx, being based on the ideas of the original Permissions 2/3 series, uses the same general style as many other permissions managers.  Plugins, PEX, and bukkit itself assign lines of text, called _permission nodes_, to represent the various commands, features and events offered.

## Contents <a name="wiki-index"></a>
* <a href="#pex-perm-terms">Permissions Terminology</a>
* <a href="#pex-perm-hierarchy">Permissions Hierarchy</a>
* <a href="#pex-yaml-notes">PEX File Format (YAML)</a>

### Permissions and Server Terminology<a name="pex-perm-terms"></a> <a href="#index">(top)</a>
* Server Console (AKA Console); The window that appears when the server is started.  Displays server and plugin startup information, as well as server and plugin errors.
* Global Permissions:  Permissions that are applied to all worlds on a server.
* World Specific Permissions: Permissions that are applied _only_ to _specified_ worlds.
* Users: Your players.
* Group: A name given to a set of permission nodes, often used to designate various levels of support on a server.
 * Groups can have global and world specific permissions, as well as other information used by other plugins.
* Node: A line of text that represents a command, action or ability.  For example, the /give command in bukkit has the node of bukkit.command.give
* Negation: Mark a node as not available.  Generally used only in certain specific situations.
* Inheritance: The ability of a group to have the permissions from another group automatically apply.  PEX supports group and world level Inheritance.
* Metadata: (Also know as damage value) Metadata is another value added to an item ID number for various things, such as the different colours of wool blocks, the position of a switch, if a door is open or not, and so on.  Primary used with [[Modifyworld]].

### Permissions Hierarchy<a name="pex-perm-hierarchy"></a> <a href="#index">(top)</a>
PEX supports both a file based and SQL permissions hierarchy.  For the purposes of explanation and ease of visualization, the following example will use a file based permissions hierarchy.
```yaml
users:                                            <- Users Section
    t3hk0d3:                                      <- Player Name
        group:                                    <- Player Group(s) Section
        - default                                 <- Player Group Name
        permissions:                              <- Player Specific Permissions Section
        - permissions.*                           <- Permissions node
        worlds:                                   <- World Specific Permission Section
            world:                                <- World designator
                permissions:                      <- World Specific Permission Group
                - test.*                          <- World Specific Permission
                group:                            <- World Specific Group Section
                - testers                         <- World Specific Group
                prefix: '&5[YARR]&f'              <- World Specific Prefix
groups:                                           <- Group Section
    default:                                      <- Group Name
        default: true                             <- Default Group Setting
        permissions:                              <- Group Permissions Section
        - -modifyworld.blocks.interact.23         <- Negated Permission Node
        - modifyworld.*                           <- Permission Node
    admins:
        inheritance:                              <- Group Inheritance Section
        - default                                 <- Groups) To Inherit From
        permissions:
        - example.permission
        - -punish.noobs
        options:                                  <- Group Options Section
            test.test: '100500'                   <- Extra Data
            rank: '1'                             <- Rank Designator
        worlds:
            nether:
                permissions:
                - nocheat.fly
                prefix: '&7[ADMIN FROM HELL]'
    testers:
        inheritance:
        - admins
        options:
            test.test: '9000'
worlds:                                           <- World Specific Section
    nether:                                       <- World Name
        inheritance:                              <- World Inheritance Section
        - world                                   <- World To Inherit From
```
### PEX File Format (YAML)<a name="pex-yaml-notes"></a> <a href="#index">(top)</a>
PEX, like many other plugins, uses a format for it's files called YAML (YAML Ain't Markup Language, see http://yaml.org/ if you want to know more).  YAML, unlike some other file formats, is _**very**_ picky about the formatting and characters used.  Config files used by PEX, including the permissions file, _**must**_ be indented correctly!  Capitalization matters as well!

The rules for YAML as they apply to PEX are:

* Certain characters are reserved for use by YAML.  Some of the characters are <code> ' - : #</code> and <code>%</code>.  If the data for an entry is going to use one of those characters, it must be in quotes.
 * <code>%prefix%player%suffix> &e%message</code> is invalid.  <code>"%prefix%player%suffix> &e%message"</code> is valid
* Any entries that are made of numbers only <b><em>must</em></b> be in quotes.
 * <code>rank: 1000</code> or <code>45625:</code> is invalid.  <code>rank: '1000'</code> or <code>'45625':</code> is valid.
* Tabs are <b><em>not allowed</em></b> to be in the file anywhere, unless it is in quotes.  Any place where you would use a tab <b><em>must</em></b> use exactly two spaces.
* Each group must start at the very beginning of the line, and each section contained within that section <b><em>must</em></b> be indented.

Due to the regex support in PEX, there are other characters that one has to be aware of.  Characters such as <code>} { ) ( ?</code> and <code>*</code> must be quoted or escaped (a backslash works well).  This isn't a YAML limitation, but is a similar situation to the reserved characters in YAML.

<table width="100%"><tr><td>Previous: [[Features]], Next: [[Plugin-Configuration]]</td></tr></table>