This enrolment method provides an interactive
way to be enrolled in a course based on some 
custom (or not standard) user profile field value.

If profile field is not configured, some standard user
attributes can be used.

X.X.0002 - 2020050800
#######################

Accept local course groups as target group.
Transports customint3 to customchar3

=============== 2025011400 (X.X.0003) :

Coding style: the PSR12 operator spacing rules are now disabled at the top of the PHP files, as string concatenations are
written without spaces. No functional change.
Coding style: the header docblock of the PHP files is now followed by a single blank line.
Coding style: useless MOODLE_INTERNAL checks are removed from the PHP files that only declare a class.

=============== 2025011400 (X.X.0004) :

Fix: the expressions using several profile fields were run through eval(), so a user could inject code from a profile
field. They are now evaluated by the plugin, AND still taking precedence over OR.
Fix: the group selector of the enrolment form received records instead of group names.
Coding style: phpcs and phpmd findings fixed.
