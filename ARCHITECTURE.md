## 🌱 Sapling

### 📝 Ideas
- Create a custom framework that automatically creates a React frontend, Python backend, and Postgres database template on run
- Users just have to run the following command to setup their dev environment:
```bash
sapling create my-app
sapling dev
```
- This ultimately creates the following:
```bash
Frontend
Backend
Database
```
- The template is great because it allows for users to not have to worry as much about tedious boilerplate code, they can build from a premade template
- Each layer will have a parent folder for `src` files as well as `backend` and `database`. Each will contain necessary baseline files