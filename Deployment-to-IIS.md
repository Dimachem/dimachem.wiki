
Environment setup

* install MySQL (server, ODBC connector 32bit and workbench 32bit => wbcopytables.exe)
 * configure ODBC connection
  * Microsoft Access Driver
  * Name: CHEMFIL1 A97
  * ...
* install Git for Win => http://git-scm.com/download/win
* install Ruby => http://rubyinstaller.org/
 * Ruby => C:\Ruby\Ruby23
 * Dev Kit => C:\Ruby\tools
* check README for "System dependencies"
* Node.js maybe required

* install HttpPlatformHandler
 * http://download.microsoft.com/download/8/B/1/8B1DDE49-503D-4159-9418-76C4A365B70B/httpPlatformHandler_x86.msi
 * http://download.microsoft.com/download/0/2/C/02CF3C6A-2ED8-43D3-9779-6376EBB80E8A/httpPlatformHandler_amd64.msi
* edit web.config file in the same root folder as my Rails app
* if running in a subdirectory then change /config.ru
* edit permissions (right click on web app) giving IIS_IUSRS full control

* config IIS application pool - Advanced Settings
 * Start mode: Always Running
 * Idle Timeout: 240 min (align with Devise setting)

Deployment procedure

* change dir to project location and pull source
* (initial time) create linked directory
 *  mklink /d "uploads" "\\VPROD1\data\DATA\MYSQL\uploads"
* bundle install
* (inital time) bundle exec rake db:create RAILS_ENV=production
* (inital time) bundle exec rake db:create RAILS_ENV=production_sync
* bundle exec rake db:migrate RAILS_ENV=production
* (initial time) bundle exec rake db:seed RAILS_ENV=production
* update arg_target_password and CHEMFIL1_DEVELOPMENT for environment in .bat
* (once) run db\chemfil1\201605211310_New_Product_Progress_Data_migration_data.bat
* set RAILS_ENV=production& bundle exec rake assets:precompile