# Linux Cheat Sheet — Weeks 2-3
## Week 2 files, permissions, processes
1. cd ~/practice-week2 — go to a folder
2. ls -l — list with permissions, owner, size
3. pwd — show where I am
4. ls -la — list everything, including hidden files
5. mkdir archive — make a folder
6. touch report.txt data.txt — make empty files
7. cp notes.txt archive/ — copy a file
8. ls archive/ — peek inside a folder without going in
9. mv data.txt archive/ — move a file
10. echo "hello linux world" > report.txt — write text into a file
11. cat report.txt — read a file
12. grep linux report.txt — search for a word in a file
13. grep windows report.txt — no match prints nothing
14. chmod 644 notes.txt — I read/write, others read only
15. chmod 000 notes.txt — nobody can read it
16. chmod 600 notes.txt — private, only I can read/write
17. sleep 120 & — start a process in the background
18. ps aux | grep sleep — find a running process
19. kill 5032 — stop a process by its PID
20. echo "theme=dark" > app.conf — make a config file
21. nano app.conf — edit a file (Ctrl+O save, Ctrl+X exit)
22. cat app.conf — check the config change
23. cd — go home
24. tar -czf backup.tar.gz practice-week2 — archive a folder
25. ls -lh backup.tar.gz — list with human-readable sizes
26. sudo adduser testuser — make a new user (sudo password hidden, then the new user's password, Enter to skip details)
27. id testuser — check a user exists (uid=1001)
28. find ~/practice-week2 -name "drill2.txt" — find a file by name, shows every copy
29. less report.txt — read a file page by page (q to quit)
30. rm drill2.txt — delete a file (no undo, only files I made)
31. chmod 755 report.txt — user read/write/execute, others read/execute
32. top — live list of running processes (q to quit)
33. journalctl --no-pager -n 10 — last 10 system log lines
34. sudo -l — see what I can run with sudo
35. ls / — list the root directory
36. sudo ls /root — list root's home folder (empty on a fresh system)
37. sudo chown testuser warmup2.txt — change a file's owner
38. sudo chgrp testuser warmup2.txt — change a file's group
39. sudo chown msaliba:msaliba warmup2.txt — change owner and group together
40. grep needs a word AND a file — no file means it waits for keyboard input; Ctrl+C stops it
41. | sends output into the next command; && runs the next command only if the first one worked
## Week 3 - services, ssh, packages, logs
42. systemctl list-units --type=service --state=running — list the services that are running
43. systemctl status ssh — check one service's status (look for Active: active or inactive)
44. sudo systemctl start ssh — start a service
45. ssh msaliba@localhost — connect to your own machine (type yes, then your password; exit to log out)
46. sudo apt update && sudo apt install -y tree — update the package list, then install a package
47. tree --version — check an installed program's version
48. journalctl -u ssh --no-pager -n 10 — read one service's last 10 log lines
49. sudo systemctl stop ssh — stop a service
50. sudo systemctl enable ssh — make a service start on boot
51. systemctl is-enabled ssh — check if a service starts on boot
52. apt show tree — show a package's details (version, size, description)
53. htop — live view of processes, CPU and memory (q to quit; mouse works)
54. sudo grep sshd /var/log/auth.log | tail -5 — find SSH logins in the login log, last 5
55. q — quit a pager (less) or htop
56. chmod u+x file — add execute permission for the owner (symbolic)
57. chmod o-r file — remove read permission for others (symbolic)
58. ln file hardlink.txt — create a hard link (same file, second name)
59. ln -s file softlink.txt — create a soft/symbolic link (points at the file)
60. zip -r archive.zip dir — zip a whole directory
61. unzip -l archive.zip — list what's inside a zip without extracting
62. lsb_release -a — show distro name and version
63. cat /etc/os-release — show distro info from the system file
64. free -h — show memory and swap usage (human-readable)
65. df -h — show disk space usage (human-readable)
66. lscpu — show CPU model, count, and architecture
67. sudo apt remove -y packagename — remove an installed package
68. sudo systemctl restart ssh — stop and start a service again
69. sudo systemctl disable ssh — stop a service starting on boot (enable reverses it)
70. journalctl -u ssh -f — follow a service's log live (Ctrl+C to stop)
