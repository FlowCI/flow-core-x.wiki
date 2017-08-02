Welcome to the flow-platform wiki!


# Development Rule

**code style:**
 
Using standard google java code style with 120 character max length of line. Please check `./settings/intellj-java-google-style.xml` for Intellj code style file, `./settings/google_checks.xml` for check style file. 
 
**branch naming:**
- feature: feature/{component}/{feature name}
- bug: fix/{component}/{bug name}


# Overall Architecture (v0.1)

![](https://images-cdn.shimo.im/mOnUbmzpXAE9gyQA/image.png)

# Components

## flow api

## flow control center

![](https://images-cdn.shimo.im/EphOHPRYws4yP3fW/image.png)

![](https://images-cdn.shimo.im/FlhnWHxEKJoODTXU/image.png)

#### Instance Manager 

To control instance by cloud provider, the naming rule is {provider name}InstanceManager 

#### Zone Service
#### Agent Service
#### Cmd Service

## Domain and Class Diagram

![](https://images-cdn.shimo.im/lJ2vpldYUJ0aVf4e/image.png)

![](https://images-cdn.shimo.im/3wgYbkRv1K0APn6E/image.png)

# Agent

![](https://images-cdn.shimo.im/9FoYJloGLlsiKfLu/image.png)
