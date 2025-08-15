### Useful Resources, Tutorials, & Benchmark Projects

### Useful Videos

### Watch (~15m): [Nextcloud Setup Guide (2025) – Self-Host with Docker & Nginx on a Linux Server!](https://www.youtube.com/watch?v=khgJXZ6fh6Y&list=PLIh6_-bqqkTjPGz-daa-znRPN6NPY1s5j&index=3)
  * ...in a **useful playlist**: **[Nextcloud Docker Setup Series](https://www.youtube.com/playlist?list=PLIh6_-bqqkTjPGz-daa-znRPN6NPY1s5j)** from **Stefan K.** at [The SysAdmin Hub](https://www.youtube.com/@TheSysAdminHub)
  * Resources (from Description): 
    * via **[public share](https://cloud.thesysadminhub.com/s/MYJq7Fmnxs2yNAS)** from [his private Nextcloud instance](https://cloud.thesysadminhub.com)
      * 💡 Have questions about Nextcloud, Docker, or Linux? 
      * #️⃣ 💬 Join the Discussion!  
        * Chat with me on [our Nextcloud instance!](https://cloud.thesysadminhub.com)
      * 🔗 Resources & Links:
        * 📥 Nextcloud [Official Docs](https://hub.docker.com/_/nextcloud/)
        * 🐳 Docker-Compose [Docs](https://docs.docker.com/compose/)
  * Contact Info for Stefan K. in Germany
    * You can book [a free video call with me](https://cloud.thesysadminhub.com/apps/calendar/appointment/DoCZA5xZCFZn) to discuss any questions you might have
    * email: contact@thesysadminhub.com
    * His [Fiverr Contact](fiverr.com/s/AylGG7X)
    * His [Nextcloud Demo](cloud.thesysadminhub.com)

  * Additional High-Value Videos from Stefan K.:
    * Watch (~20m): [Turn Your WebServer Into a Fort with NGINX + Let’s Encrypt + HTTP/2](https://www.youtube.com/watch?v=EVnzFr4lmdQ&list=PLIh6_-bqqkTgFtliX6-zAq4sstWdIb92f)
playlist: [Linux Series 2025](https://www.youtube.com/playlist?list=PLIh6_-bqqkTgFtliX6-zAq4sstWdIb92f)
    * Watch (~9m): [Master tmux in Minutes – Boost Your Linux Productivity! | Linux Series 4 2025](https://www.youtube.com/watch?v=yRmkgHd0nYg)
    * Watch (~18m): [Master Docker-Compose: Run Multiple Containers with Ease! (Beginner Guide)](https://www.youtube.com/watch?v=9xZqnsQ-EFM)

---

### Watch (~18m) video: [NextCloud Setup - 200GB Free Cloud Storage on Oracle Cloud](https://www.youtube.com/watch?v=iBODItwRFvU&list=PLSk3zfDlC1f_Up6GBgckMIqLdS_HRjdEy&index=12&t=0s)
* This video is oriented towards deployments of Nextcloud in conjunction with a reverse proxy using HCP (Hestia Control Panel)...
  * ...which is an awesome project offering drop-in-and-play web platform functionality
    * ...oriented towards Apache/PHP type projects, like WordPress & Drupal
    * ...as well as some other really cool offerings 
  * Now, HCP does (or did) offer an Integrated Nextcloud deployment option...
    * ...which currently (c2025-Q2) has its own set of issues and complexities...
      * ...including some required PHP version compatibility reconfiguration;
        * (depending upon the version of PHP that comes with your OS of choice
          * ...for our project, using Ubuntu v24, the PHP version had to be rolled back
          * ...but the process for doing this (even though available via the GUI) was... obscure.
      * ...as well as a bunch of other obscure Apache **and** PHP configuration requirements for the reverse proxy...
        * ...which does not seem to be well understood by the community;
          * ...at least as evidenced by useful benchmark projects & templates; 
        * ...and which seems to only gain some offhand support from the dev team;
          * ...who, understandably, are focused on their needs for their HCP platform       