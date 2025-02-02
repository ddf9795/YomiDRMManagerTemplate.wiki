Next: [[Preparing MongoDB|Preparing-MongoDB]]

# A message before we begin
Properly setting up and using the DRM Manager solution required an advanced understanding of multiple programming languages, and in personal use, a small amount of disposable income. This solution will not be useful for everyone, and your use should be subject to the following pros and cons:

**Pros:**
* Real-time whitelist updates without the need to repackage and update mods themselves
* Infinitely scalable to as many mods as needed
* Easy visualization and modification of whitelists
* Slots easily into existing whitelist systems

**Cons:**
* Requires an understanding of **Non-Yomi based Godot** and **JavaScript**
* Requires a small amount of upkeep costs due to being a Web API
* Requires an internet connection to access skins
* Not particularly useful for managing very small amounts of whitelists

If you decide that this solution is still for you, then feel free to proceed.

# Assumptions
This guide assumes that you will be using [Heroku](https://www.heroku.com/) to host your Web API. It is possible to use other hosting platforms, but you will need to modify some code and extrapolate some steps to suit your platform of choice.
This guide also assumes that you already have the necessary accounts already set up; I'm hoping you don't need to be walked through the process of signing up for a website.

# Requirements
* A GitHub account.
* A [Heroku](https://www.heroku.com/) account.
* A [MongoDB Atlas](https://www.mongodb.com/) account.
* A valid credit card (for Heroku billing).

Next: [[Preparing MongoDB|Preparing-MongoDB]]