# ATLAS Core Platform Modules

These modules are required for the system to function.

They must be implemented before feature modules.

# AUTH MODULE

Core Features

login
logout
register
password reset
email verification
session management
token authentication
local authentication

Admin Features

approve user
reject user
disable user
force password reset

UI Features

login screen
register screen
forgot password
session indicator

# USERS MODULE

Core Features

create user
edit user
delete user
disable user
profile settings
preferences

Fields

name
email
role
status
avatar
preferences

Admin Features

edit roles
disable account
reset password

Widgets

user list
active users
pending users

# ADMIN MODULE

Core Features

approve users
manage modules
enable modules
disable modules
view logs
view agent actions
manage automation
system settings

Admin Dashboard

pending approvals
system status
active users
agent activity
automation rules

Permissions

super admin
admin
user

# PERMISSIONS MODULE

Core Features

role based permissions
module permissions
action permissions
agent permissions

Roles

admin
member
viewer

Permissions

read
write
delete
automation
agent

# HOUSEHOLDS MODULE

Core Features

create household
invite users
remove users
roles per household
shared data

Fields

household name
owner
members
settings

Roles

owner
admin
member

# NOTIFICATIONS MODULE

Core Features

alerts
automation alerts
agent alerts
reminders
system notifications

Types

info
warning
error
success

Channels

in app
email optional

# SEARCH MODULE

Core Features

global search
module search
entity search

Features

search across modules
filter results
quick open

# FILES MODULE

Core Features

attachments
upload
delete
link to entities

Supported

images
documents
notes

# SETTINGS MODULE

Core Features

theme
dashboard layout
preferences
agent settings
automation settings

User Settings

theme
notifications
layout

System Settings

modules
agent
storage
security
