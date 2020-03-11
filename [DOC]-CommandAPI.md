## Commands
All commands **must** extend the `BaseCommand` class. (this documentation is for reference purposes only).

### BaseCommand
```php
    /**
     * This is where you would set your arguments and permissions.
     * @return Void
     */
    abstract protected function prepare(): void;

    /**
     * This is called after argument checks (when the command is ran)
     * @return Void
     */
    abstract protected function onRun(CommandSender $sender, Array $args): void;

    /**
     * @param String $name - The name of the command.
     * @param String $description - The description of the command.
     * @param Array|Null $aliases - The aliases of the command. (If any)
     */
    public function __construct(String $name, String $description, Array $aliases = []);

    /**
     * Change the command description to the usageMessage
     * @return Void
     */
    public function overwriteDescription(): void;

    /**
     * @return Array[CommandPermission]
     */
    public function getPermissions(): Array;

    /**
     * @return Array[Argument]
     */
    public function getArguments(): Array;

    /**
     * @return Bool - Whether or not the command is silent.
     */
    public function isSilent(): Bool;

    /**
     * Change the silence status of the command.
     * @return Bool - Whether or not the command is silent.
     */
    public function setSilent($v = true): Bool;

    /**
     * @param Argument $arg - Registers an argument to the command.
     * @return Bool - Whether or not the argument was succesfully registered.
     */
    protected function addArgument(Argument $arg): Bool;
    /**
     * @param Float $arg - Unregisters an argument to the command.
     * @return Bool - Whether or not the argument was succesfully unregistered.
     */
    protected function removeArgument(Argument $arg): Bool;

    /**
     * Registers a permission to the command.
     * @param CommandPermission $permission - Permission
     * @return Bool - Whether or not the command was succesfully registered.
     */
    protected function addPermission(CommandPermission $permission): Bool;

    /**
     * Registers a permission to the command.
     * @param CommandPermission $permission - Permission
     * @return Bool - Whether or not the command was succesfully unregistered.
     */
    protected function removePermission(CommandPermission $permission): Bool;
```
### Command Manager
```php
    /**
    * @param BaseCommand $command - Command to register
    * @param String $plugin - Plugin Name
    * @param String $label - Command label
    * @return Bool - Whether or not it was successful
    */
    public static function addCommand(BaseCommand $command, String $plugin = 'RaptorsCore', String $label = null): Bool;

    /**
    * Removes a command from the command API
    * @param BaseCommand $command - Command to register
    * @return Bool - Whether or not it was successful
    */
    public static function removeCommand(BaseCommand $command): Bool;

    /**
    * Returns all commands registered.
    * @return Array[BaseCommand]
    */
    public static function getCommands(): Array;

    /**
    * Registers a permission to the Permission Manager.
    * @return void
    */
	public static function registerPermission(CommandPermission $permission): void;
```