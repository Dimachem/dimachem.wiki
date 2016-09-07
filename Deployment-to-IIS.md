
Environment setup

* install MySQL
* install Git for Win => http://git-scm.com/download/win
* install Ruby => http://rubyinstaller.org/
* * Ruby => C:\Ruby\Ruby23
* * Dev Kit => C:\Ruby\tools
* check README for "System dependencies"

* install HttpPlatformHandler
     => http://download.microsoft.com/download/8/B/1/8B1DDE49-503D-4159-9418-76C4A365B70B/httpPlatformHandler_x86.msi
     => http://download.microsoft.com/download/0/2/C/02CF3C6A-2ED8-43D3-9779-6376EBB80E8A/httpPlatformHandler_amd64.msi
* edit web.config file in the same root folder as my Rails app
* if running in a subdirectory then change /config.ru


Deployment procedure

* change dir to project location
* * bundle install
* * rake db:create