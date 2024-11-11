Welcome to the Webserv Wiki Homepage.

If you want to know more about the project, check out the page [[How-Webserv-Works:-Quick-Overview]].

# Communications
## 11.11.2024, from tsanglar
**Documentation**
- I've just opened the wiki! Cool, isn't it? Maybe we could use it to collaborate.
- I took some time to create diagrams for different parts of the project. They're not perfect, but you should take a look, especially at the *HTTP Request* diagram. You can find them on the pages:
  > - [[All Diagrams]]
  > - [[How-Webserv-Works:-Quick-Overview]]
- I've added some of my *dirty-chat-GPT* documentation about some functions and structs we use in the project. I prefixed these pages with `z_` so they appear at the bottom of the side menu. Sorry, it’s in French, but feel free to translate it (automatically) to English if needed.

**GitHub**
As I mentioned on Discord, I created some branches: `dev`, `prod`, and `thibault`. The code is currently the same on `prod`, `dev`, and `main`.
- I suggest deleting the main branch (since we don’t need it), or deleting the `prod` branch and renaming `main` as `prod`.
- You just need to `git pull` one branch and create your own. Then we will push to `dev`.

# Todo List
## tsanglar
- [ ] Handle multiple values for configuration file directives (for directives `server_name` and `error_page`)