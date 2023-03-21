#### Recommended: Track your changes

Step 1. Install Git (for Linux, Mac or Windows).

Step 2. Init git locally and do the first commit:

```bash
git init
git add *
git commit -m "Initial Commit"
git branch -M main
git remote add origin https://github.com/repo_demo/demo.git
git push -u origin main
```

Step 3. Set up a free account on github or bitbucket and make a copy of the repo there.

### Criar um tag
```bash
git tag -a v0.1 -m "Versão do GeoCEM com estilo básico"
```
### Listar tags
```bash
git tag
```
### Entrar no tag
```bash
git checkout v0.1 
```

