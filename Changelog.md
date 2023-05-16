# v0.9.3 (2023.05.16)
- [bugfix] Fixed a bug where in some cases only administrators could use the shared network printer function
- [bugfix] Fixed Windows 7 issues caused since version 0.9.1 

# v0.9.2 (2023.05.01)

- [bugfix] PDF background action
- [feature] Automatic recipient(s) recognition for email client action

# v0.9.1 (2023.04.18)

- [feature] Windows ARM64 support (Surface, Windows on Apple M1/M2/M3)
- [feature] 256-bit AES encryption
- [feature] Ask for SMTP e-mail recipient if not specified
- [feature] Light/Dark Theme
- [update] iText7

# v0.9.0 (2023.03.28)

- [feature] Network printing support
- [feature] SVG file support
- [update] Ghostscript 10.01.1
- [update] Changed default time server
- [bugfix] PDF/X code regression
- [setup] Visual C++ Redistributable 14 dependency check

# v0.8.9 (2023.03.22)

- [feature] Scripting Interface

# v0.8.7 (2023.03.21)

- [feature] Optical Character Recognition (OCR)
- [feature] Added PDF/A-3b
- [feature] Added PDF/Image
- [feature] Added more settings to the Print Job window
- [feature] Application Settings -> General -> Print Job Window -> Stay on top
- [feature] OutputPath Parameter
- [misc]    Optimizations

# v0.8.6 (2023.03.16)

- [feature] Profile Settings -> Actions -> Run Script -> Hide the process execution
- [feature] Config parameter e.g. to deploy settings in enterprise environments
- [bugfix]  Unicode support in usernames
- [bugfix]  Printing is now working for ghostscript parameters with east-asian characters
- [bugfix]  Profiles for additional printers work now (Application Settings -> Printers -> Profile)
- [misc]    Optimizations for Windows Remote Desktop

# v0.8.5 (2023.03.11)

- [update]	Update to Ghostscript 10
- [bugfix]  MapiClient (thx to christian1980nrw)
- [bugfix]  FtpConnection (thx to droshcom)
- [bugfix]  Typo Czech.ini (thx to PetrTodorov)
- [bugfix]  Fixed printing via UWP print dialog
- [feature] OpenViewer setting (thx to victorromeo)
- [feature] Batch Printing
- [misc]	Optimizations

# v0.8.4 (2019.06.11)

- [bugfix]  Unicode filename support (thx to daooze for bugreport)

# v0.8.3 (2019.05.31)

- [bugfix]  Starts under System-Account
- [cleanup] Migrated code from c++ to c#
- [update]  Ghostscript 9.27
- [bugfix]  Author metadata

# v0.8.1 (2019.02.10)

- [bugfix] Performance boost for RDS environments

# v0.8.0 (2019.02.10)

- Initial version
