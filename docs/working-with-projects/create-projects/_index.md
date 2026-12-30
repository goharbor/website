---
title: Create Projects
weight: 20
---

A project in Harbor contains all repositories of an application. Images cannot be pushed to Harbor before a project is created. Role-Based Access Control (RBAC) is applied to projects, so that only users with the appropriate roles can perform certain operations.

There are three types of project in Harbor:

* **Public**: Any user can pull images from this project. This is a convenient way for you to share repositories with others.
* **Internal**: Any authenticated user can pull images from this project. Anonymous users cannot access the project. This is a convenient way to share repositories with all users of your Harbor instance while keeping them hidden from unauthenticated visitors.
* **Private**: Only users who are members of the project can pull images

{{< note >}}
A Harbor system administrator can also create a proxy cache project. See more about how to [Configure a Proxy Cache](../../administration/configure-proxy-cache/) project.
{{< /note >}}

You create different projects to which you assign users so that they can push and pull image repositories. You also configure project-specific settings. When you first deploy Harbor, a default public project named `library` is created.

## Prerequisites

Log in to Harbor with a Harbor administrator or project administrator account.

## Procedure

1. Go to **Projects** and click **New Project**.
1. Provide a name for the project.
1. (Optional) Select the **Access Level** for the project.

    If you set the project to **Public**, any user can pull images from this project. If you set the project to **Internal**, any authenticated user can pull images from this project, but anonymous users cannot. If you leave the project set to **Private**, only users who are members of the project can pull images. You can change the access level of a project at any moment after you create the project.

    ![create project](../../img/new-create-project.png)

5. Click **OK**.

After the project is created, you can browse summary, repositories, helm charts, members, labels, scanner, p2p preheat, policy, robot accounts, logs and configuration using the navigation tab.

![browse project](../../img/new-browse-project.png)

There are two views to show repositories, list view and card view, you can switch between them by clicking the corresponding icon.

![browse repositories](../../img/browse-project-repositories.png)

Project properties can be changed by clicking "Configuration".

* To make all repositories under the project accessible to everyone, select the `Public` checkbox.

* To prevent un-signed images under the project from being pulled, select the `Prevent vulnerable images from running` checkbox. For more information about content trust, see [Implementing Content Trust](../project-configuration/implementing-content-trust.md).

![browse project](../../img/project-configuration.png)


## Searching Projects, Repositories and Helm charts
Entering a keyword in the search field at the top lists all matching projects, repositories and helm charts. The search result includes both public and private repositories you have access to.

![browse project](../../img/new-search.png)

## What to Do Next

[Assign Users to a Project](add-users.md)
