<<<<<<< HEAD
# Zen Journal API 🧘

A FastAPI-based journal API deployed on AWS using a private EC2 instance and Amazon RDS MySQL.

The project started as a simple FastAPI application using SQLite and was later migrated to a cloud-based AWS architecture.

---

## 🏗️ Current Architecture

```text
                         AWS VPC
                            │
             ┌──────────────┴──────────────┐
             │                             │
        Public Subnet                 Private Subnet
             │                             │
      ┌──────────────┐              ┌──────────────┐
      │ Bastion Host │───── SSH ───▶│  Zen API EC2 │
      └──────────────┘              │   FastAPI    │
                                    │ Uvicorn :8000│
                                    └──────┬───────┘
                                           │
                                      MySQL :3306
                                           │
                                           ▼
                                    ┌──────────────┐
                                    │  Amazon RDS  │
                                    │    MySQL     │
                                    └──────────────┘
```

### Current AWS Components

- Amazon VPC
- Public subnet containing the Bastion Host
- Private subnet containing the Zen API EC2 instance
- Amazon RDS MySQL for persistent database storage
- Security Groups controlling communication between components
- SSH access through the Bastion Host

> **Note:** An Application Load Balancer has not been implemented yet.

---

## 🚀 Features

The API currently supports:

- Create journal entries
- Retrieve all journal entries
- Retrieve a journal entry by ID
- Update journal entries
- Delete journal entries
- Mood categorization
- Persistent storage using MySQL

### Supported Moods

- `happy`
- `calm`
- `sad`
- `angry`
- `anxious`
- `grateful`
- `excited`
- `neutral`

---

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Backend | Python, FastAPI, Pydantic |
| ORM | SQLAlchemy |
| Server | Uvicorn |
| Database | SQLite → MySQL |
| Cloud | Amazon EC2, Amazon RDS |
| Networking | Amazon VPC, Subnets, Security Groups |
| Access | Bastion Host, SSH |

---

## 📁 Project Structure

```text
Zen_API/
└── app/
    ├── main.py
    ├── database.py
    └── venv/
```

### `main.py`

Contains the FastAPI application, API endpoints, Pydantic models, and SQLAlchemy database models.

### `database.py`

Handles the SQLAlchemy engine, database sessions, and database configuration.

---

## 🗄️ Database

The application originally used SQLite and was later migrated to MySQL on Amazon RDS.

The database contains:

- `users`
- `journals`

The relationship between the tables is:

```text
users
  │
  │ 1
  │
  │ *
journals
```

Each journal entry references a user through the `user_id` foreign key.

---

## 🔄 SQLite → MySQL Migration

The application's persistence layer was migrated from SQLite to Amazon RDS MySQL.

The migration involved:

1. Creating the RDS MySQL database
2. Connecting the private EC2 instance to RDS
3. Updating the application's database configuration
4. Creating the required tables in RDS
5. Migrating existing application data

The original SQLite database was preserved as the source database.

---

## ☁️ AWS Deployment

### VPC

The application is deployed inside an AWS VPC with separate public and private subnets.

```text
VPC
├── Public Subnet
│   └── Bastion Host
│
└── Private Subnet
    ├── Zen API EC2
    └── RDS MySQL
```

### Bastion Host

The Bastion Host is located in the public subnet and provides SSH access to the private Zen API EC2 instance.

```text
Developer Laptop
       │
       │ SSH
       ▼
Bastion Host
       │
       │ SSH
       ▼
Private Zen API EC2
```

### Zen API EC2

The FastAPI application runs on an EC2 instance inside the private subnet.

The application listens on port `8000`.

The EC2 instance does not have a public IPv4 address.

### Amazon RDS

Amazon RDS MySQL provides persistent database storage.

The database is accessible from the Zen API EC2 instance through MySQL port `3306`.

Database credentials are provided through the `DATABASE_URL` environment variable.

---

## 🔐 Security

- Application EC2 is deployed in a private subnet
- RDS is not publicly exposed
- Bastion Host is used for SSH access
- Security Groups control traffic between components
- Database credentials are stored using environment variables
- Private keys and credentials are not committed to Git

---

## ▶️ Running the API

Activate the virtual environment:

```bash
source venv/bin/activate
```

Start the application:

```bash
uvicorn main:app --host 0.0.0.0 --port 8000
```

FastAPI Swagger documentation is available at:

```text
/docs
```

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/journals` | Get all journals |
| `GET` | `/journals/{journal_id}` | Get a journal |
| `POST` | `/journals` | Create a journal |
| `PUT` | `/journals/{journal_id}` | Update a journal |
| `DELETE` | `/journals/{journal_id}` | Delete a journal |

### Example Request

```json
{
    "content": "I am staying consistent with my engineering journey",
    "mood": "happy"
}
```

---

## 📚 What I Learned

- Building REST APIs with FastAPI
- Pydantic data validation
- SQLAlchemy ORM
- Relational database design
- Foreign keys
- SQLite → MySQL migration
- AWS VPC networking
- Public vs private subnets
- Bastion Host architecture
- EC2 deployment
- Amazon RDS
- Security Groups
- Environment-based configuration
- SSH access to private infrastructure
- Separation of application and database layers
=======
# zen-journal-api



## Getting started

To make it easy for you to get started with GitLab, here's a list of recommended next steps.

Already a pro? Just edit this README.md and make it your own. Want to make it easy? [Use the template at the bottom](#editing-this-readme)!

## Add your files

* [Create](https://docs.gitlab.com/user/project/repository/web_editor/#create-a-file) or [upload](https://docs.gitlab.com/user/project/repository/web_editor/#upload-a-file) files
* [Add files using the command line](https://docs.gitlab.com/topics/git/add_files/#add-files-to-a-git-repository) or push an existing Git repository with the following command:

```
cd existing_repo
git remote add origin https://gitlab.com/Arsh-Dhillon1/zen-journal-api.git
git branch -M main
git push -uf origin main
```

## Integrate with your tools

* [Set up project integrations](https://gitlab.com/Arsh-Dhillon1/zen-journal-api/-/settings/integrations)

## Collaborate with your team

* [Invite team members and collaborators](https://docs.gitlab.com/user/project/members/)
* [Create a new merge request](https://docs.gitlab.com/user/project/merge_requests/creating_merge_requests/)
* [Automatically close issues from merge requests](https://docs.gitlab.com/user/project/issues/managing_issues/#closing-issues-automatically)
* [Enable merge request approvals](https://docs.gitlab.com/user/project/merge_requests/approvals/)
* [Set auto-merge](https://docs.gitlab.com/user/project/merge_requests/auto_merge/)

## Test and Deploy

Use the built-in continuous integration in GitLab.

* [Get started with GitLab CI/CD](https://docs.gitlab.com/ci/quick_start/)
* [Analyze your code for known vulnerabilities with Static Application Security Testing (SAST)](https://docs.gitlab.com/user/application_security/sast/)
* [Deploy to Kubernetes, Amazon EC2, or Amazon ECS using Auto Deploy](https://docs.gitlab.com/topics/autodevops/requirements/)
* [Use pull-based deployments for improved Kubernetes management](https://docs.gitlab.com/user/clusters/agent/)
* [Set up protected environments](https://docs.gitlab.com/ci/environments/protected_environments/)

***

# Editing this README

When you're ready to make this README your own, just edit this file and use the handy template below (or feel free to structure it however you want - this is just a starting point!). Thanks to [makeareadme.com](https://www.makeareadme.com/) for this template.

## Suggestions for a good README

Every project is different, so consider which of these sections apply to yours. The sections used in the template are suggestions for most open source projects. Also keep in mind that while a README can be too long and detailed, too long is better than too short. If you think your README is too long, consider utilizing another form of documentation rather than cutting out information.

## Name
Choose a self-explaining name for your project.

## Description
Let people know what your project can do specifically. Provide context and add a link to any reference visitors might be unfamiliar with. A list of Features or a Background subsection can also be added here. If there are alternatives to your project, this is a good place to list differentiating factors.

## Badges
On some READMEs, you may see small images that convey metadata, such as whether or not all the tests are passing for the project. You can use Shields to add some to your README. Many services also have instructions for adding a badge.

## Visuals
Depending on what you are making, it can be a good idea to include screenshots or even a video (you'll frequently see GIFs rather than actual videos). Tools like ttygif can help, but check out Asciinema for a more sophisticated method.

## Installation
Within a particular ecosystem, there may be a common way of installing things, such as using Yarn, NuGet, or Homebrew. However, consider the possibility that whoever is reading your README is a novice and would like more guidance. Listing specific steps helps remove ambiguity and gets people to using your project as quickly as possible. If it only runs in a specific context like a particular programming language version or operating system or has dependencies that have to be installed manually, also add a Requirements subsection.

## Usage
Use examples liberally, and show the expected output if you can. It's helpful to have inline the smallest example of usage that you can demonstrate, while providing links to more sophisticated examples if they are too long to reasonably include in the README.

## Support
Tell people where they can go to for help. It can be any combination of an issue tracker, a chat room, an email address, etc.

## Roadmap
If you have ideas for releases in the future, it is a good idea to list them in the README.

## Contributing
State if you are open to contributions and what your requirements are for accepting them.

For people who want to make changes to your project, it's helpful to have some documentation on how to get started. Perhaps there is a script that they should run or some environment variables that they need to set. Make these steps explicit. These instructions could also be useful to your future self.

You can also document commands to lint the code or run tests. These steps help to ensure high code quality and reduce the likelihood that the changes inadvertently break something. Having instructions for running tests is especially helpful if it requires external setup, such as starting a Selenium server for testing in a browser.

## Authors and acknowledgment
Show your appreciation to those who have contributed to the project.

## License
For open source projects, say how it is licensed.

## Project status
If you have run out of energy or time for your project, put a note at the top of the README saying that development has slowed down or stopped completely. Someone may choose to fork your project or volunteer to step in as a maintainer or owner, allowing your project to keep going. You can also make an explicit request for maintainers.
>>>>>>> f86739e5ff0488bbdd1ef52b92ac3d2a3f5dd0fd
