#System Requirement
1. PHP 5.4 or above
2. MySQL 5.5 or above
3. Apache 2.4 or above
4. Eclipse IDE (recommend use LUNA)
5. Ubuntu 14.04, Win 7, or osX 10.9
    * Recommended OS: **Ubuntu 14.04**
6. 4 Gb RAM
    * 8 Gb RAM (if you run virtual machine)
7. Recommended web browser: Google Chrome (have better on-stock developer tools)

#Setup
1. Prepare LAMP stack 
    * For windows user, prepare XAMP
    * For mac user, prepare MAMP
2. Download project source code and extract to your targeted web server directory

#Project Structure
* **Web** _(targeted web deploy directory)_
	* **adm** _(back office)_
		* **api** _(back office REST API)_
			* **update** _(back office update script)_
			* **module** _(back office REST API module)_
		* **module** _(back office html module)_
	* **api** _(REST API)_
		* **lib** _(PHP libraries collection)_
			* **Ig** _(unified 2nd tier library to access PHP library, recommend to use this instead of direct access primitive PHP libraries)_
		* **module** _(REST API module)_
		* **template** _(default template directory, configurable)_
		* **upload** _(default upload directory, configurable)_
		* **tmp** _(default cache directory, configuration)_
		* config.php _(system configuration file, used for keeping production and back office setup)_
	* **lib** _(HTML library)_
	* **module** _(html module)_
	* **page** _(main page design, this where you design main page frame layout)_
	* **partial** _(AngularJS reusable components)_
	* log.md _(write change log or any info for end user to view)_