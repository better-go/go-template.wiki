
## Reference:

> 参考资源


- https://github.com/audreyr/cookiecutter-pypackage
- https://github.com/pydanny/cookiecutter-django
    - https://github.com/pydanny/cookiecutter-django/blob/master/cookiecutter.json
- https://github.com/golang-standards/project-layout
- https://github.com/micro/micro
    - https://github.com/micro/micro/blob/master/client/cli/new/new.go
- https://github.com/adobe/go-starter
- https://github.com/gatsbyjs/gatsby-starter-default



### cookiecutter docs:

- https://github.com/cookiecutter/cookiecutter
    - `项目脚手架`的脚手架

> install:

- https://cookiecutter.readthedocs.io/en/1.7.2/installation.html

> multi template:

- https://cookiecutter.readthedocs.io/en/1.7.2/advanced/directories.html
- 支持一个 git 下, 存放多个`目录创建模板`.

```bash

cookiecutter https://github.com/user/repo-name.git --directory="directory1-name"


```

> create a template:


- https://cookiecutter.readthedocs.io/en/1.7.2/first_steps.html
- 创建自己的项目目录模板结构


```bash
# 创建 template 文件夹: 命名格式如下(类似)
mkdir {{cookiecutter.directory_name}}
mkdir {{cookiecutter.repo_name}}

```

- `cookiecutter.json` 文件示例格式


```json
{
    "full_name": "Henry",
    "email": "xxx@gmail.com",
    "repo_name": "complexity",
    "project_short_description": "Refreshingly simple static site generator.",
    "release_date": "2013-07-10",
    "year": "2013",
    "version": "0.1.1"
}

```

