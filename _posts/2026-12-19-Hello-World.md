---
layout: blog
title: "Hello World"
description: "One part introduction, two parts guide to make your own website for (almost) free."
excerpt: "I originally set out to make myself this little slice of the internet in late 2024, with the idea in mind that I would want somewhere I would have a bit more direct control over than your average social media page. When you want to exist on the internet but also want to deal with pornography, *especially* to do with hypnosis..."
tags: misc
icon: /assets/img/internet.png
comments:
    id: 117805078168122319
---

# Hello World

Hi, hello, greetings, welcome.

I originally set out to make myself this little slice of the internet in late 2024, with the idea in mind that I would want somewhere I would have a bit more direct control over than your average social media page. When you want to exist on the internet but also want to deal with pornography, *especially* to do with hypnosis, you need to be prepared for rapid, unplanned deplatforming because someone who works at a payment processor watched The Jungle Book, or some Dr Who episode, or the entire run of Totally Spies, and when presented with the coping mechanisms of horny or scared their brain chose the latter so now it is everyone elses problem.

But even since then it has rapidly become abundantly clear that *you need to take ownership of your online presence*, and not the gentle ownership like just making a website, but get yourself a trustless VPN, use self-hosted or open source options, and generally be aggresive about your information security. The old adage goes "if a service is free then you are the product" and it has never been more true, we are now "products" in the same way a cow is a product for a butcher, and the customers are antediluvian horrors who feast on our knowledge and experiences to regurgitate it out in waxen putrescence they sculpt into hollow simulacra to be sold back to us, to replace us, to hollow us out in turn.

I could write a whole blog about all that, and maybe I will. But when trying to decide what the inaugural post for this shiney new website would be about, and while I was of course tempted to wax poetic about my utter disdain for genAI, [other](https://anthonymoser.github.io/writing/ai/haterdom/2025/08/26/i-am-an-ai-hater.html){:target="_blank"}, much [more eloquent](https://lia-sae.net/articles/2026/02/code-is-a-wedge.html){:target="_blank"} people have [already done so](https://enikofox.com/posts/generative-ai-the-social-ddos-machine/){:target="_blank"} ad infinitum, and [made the same and more points](https://eugenrochko.com/robots){:target="_blank"}, more betterer than I could, and similarly I am more personally interested in finding something positive to share with the world.

Not to say that all the issues made above are wrong to be made; far from it. And not to imply that these people are being needlessly negative; they are not. But I find, after reading a bunch of (valid) anger and depression made manifest which I wholeheartedly agree with, that I also seek out something constructive about it all; what can we do in reponse? How can we take steps to right these wrongs? How can we protect ourselves, materially or emotionally? It is these things I am more interested in finding out, and I suspect there will be more from me in this vein, eventually.

Add on top of that that I like a good meta-post, and you get this: I made a website, and you should too, and I will show you how. This post is intended for beginners with little to no experience in internet tomfoolery such as webadmin, HTML/CSS, git, and the like. I will *try* to explain things simply as possible, perhaps bordering on condescending, depending on how you read it, and I am notoriously bad at metaphores and analogies, stretching most well beyond the legal limits. You have been warned.

## What you will need

What I have used to make this website:

- A GitHub account (boo, hiss, but it is free) to host the website itself
- Optional: A domain (like ddev.games) with a DNS control panel
- The willingness to learn, and deal with, HTML, CSS, and Git
- Software to edit in. I use Visual Studio Code because it does integrate with Jekyll (we will get to this) very easily, but Notepad++ would also work just fine. So would normal Notepad, for the masochists amongst us

The domain is the only part that will cost money, and the prices vary depending on what you want, how long you want it, and the registrar you get it from, but it is entirely optional, and is the difference between this the website's URL being `deviantdveloper.github.io` and `ddev.games`, so it is up to you whether that is important to you or not.

## Setup the Github repo

The [official documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site) on this process is fairly straightforward, but falls into these rough steps:

- Make an account
- Make a new repository (think of a repo as a single project)
- Call the new repo `yourname.github.io` replacing `yourname` with whatever name you want to give it. This will be the URL if you choose not to get/use a custom domain
- Choose the visibility (public or private). Personally I like public (so long as you do not put anything sensitive there), as it lets other people learn from your website
- Click `Create Repository`

You now have the equivalent of an empty bucket where your website will go, but you need to tell Github how you want that bucket to be used: either have it just present the bucket as-is ("Publish from a branch") or have it do something to the bucket and its contents before presenting it ("Publish with a custom Github Actions workflow").

The website you are looking at now uses the latter: I write the content of this blog and other pages in simple, easy to write [markdown](https://kramdown.gettalong.org/quickref.html){:target="_blank"} (technically the "kramdown" variant) and then Github runs some magic machinations to turn it into nice, presentable, minimally cursed HTML via something called "Jekyll" (we will get to that later still). This is obviously a little more involved but gives you a nice middle ground between the sweaty suffering of hand-writing HTML for a blessed static page, and the accursed esoterica of writing something modern and responsive. The choice is yours, and generally I would reccommend you start with a simple static page to find your feet, then dive into something like Jekyll once you are good and ready. With that said, Github will offer both Jekyll and Static HTML as easy-to-configure Action workflows out of the box, so poke around as you see fit.

## The Domain (Optional)

If you want to splash out on a fancy custom domain, you will need to buy one off of a registrar, the choice of which comes with consequences both benign and malevolent. When you register a domain it is generally registered with *you* as the owner, and things like obfuscating the ower of a given domain can cost more money. A simple [who.is](https://who.is/){:target="_blank"} lookup can reveal things you really do not want to be publicly available, so finding a registrar who makes anonimity a possiblitly is worthwhile, and similarly you should probably spend some time investigating how reliable that registrar is when it comes to *keeping* anonimity when pressured.

This website's domain is provided by [njal.la](https://njal.la/){:target="_blank"} which works around this by being the official owner of the domain, and giving you direct access and control. From what I have seen and studied this setup works fine, and njal.la, while outright stating `"...we will help if there are legal merits to any formal government requests to our system. If you use our service in a way that affects anyones health or safety, we reserve the right to suspend your service."` seems fairly on the level in my opinion. Do your own research, and err on the side of caution.

If and when you have yourself a domain, you will need to point it at your Github page-to-be. Do this in the DNS control panel. Whichever registrar you go with will use slightly different names or UX flows to do this, so the main point is that you need to change your `CNAME` record named `your.domain` to point at your Github page url. So for my website here I have the two following DNS records:

|Type|Name|Content|
|CNAME|ddev.games|deviantdveloper.github.io|
|CNAME|www.ddev.games|deviantdveloper.github.io|

Why both `ddev.games` and `www.ddev.games`? I cannot recall to be honest, but the setup works so whatever. I believe it is so either can be put into the URL bar of a browser and have it work, not needing the `www` which is so very 90's.

Now, back in Github, in your page's settings, you will need to go down to `Settings > Code, planning, and automation > Pages` and in the `Custom domain` section enter your domain name, in my case `www.ddev.games`

For further reading on the subject, Github has [fairly comprehensive](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site){:target="_blank"} documentation.

## Development environment

This is where it gets more hands on, and depends on what OS you are running on your computer. *Hypothetically* all this could also be done on mobile (it is, after all, just text files) if you are not using Jekyll, but I will not go into it.

Regardless of your OS, Visual Studio Code will work, you can download it [here](https://code.visualstudio.com/download){:target="_blank"}.

You will also need a Git client. Not to be confused with Git*hub*.

### An aside on Git

[Git](https://git-scm.com/){:target="_blank"} is a VCS (Version Control System) that helps you track changes to something, and control the versions you are using.

In breif, imagine you have a page of writing (like a blog post). You have the copy that is on the internet (the `main` copy, or `live`), then you have two copies with you as well; a working copy you edit and proof read on your desk, and another copy you keep in the filing cabinet. If you do not like the edits you have made to the one on your desk you can just throw it out and take a new copy of the one in your cabinet. Alternativly if you are happy with the changes you can then put your working copy into the filing cabinet, replacing the one that was there (well, updating it with the changes anyway). You can do this over and over, and then you can do the same from your filing cabinet to the one on the internet, in either direction. This is the basics, but you can also add things called branches, but we really will not get into that. As always, I recommend having a read of the official docs, or even the wikipedia page on it, to get a basic understanding.

Suffice it to say that there are many providers that use the Git protocol (Github, Gitlab, Bitbucket, Gitgud, and so on), and there are similarly many different desktop applications that provide a user interface for it. Github provides their own [desktop client](https://github.com/apps/desktop){:target="_blank"}, which while I would not suggest it in general *will* suffice for a beginner learning the ropes, but personally I use [Fork](https://git-fork.com/){:target="_blank"} for the day to day operations, only dropping down to use the CLI (Command Line Interface) to do more complex things like fix history or unfuck something I fucked up. It would behoove you to be aware that all any desktop git application is is simply a pretty layer of buttons that perform these CLI actions, and in most cases you can open a log somewhere to see what commands your button clicks relate to. A handy way to learn as you go.

You will need to connect your Git application to your Github, and almost all git clients will have a guide on how to do this. OAuth is generally the easiest way, but sometimes you will need to use an SSH key or the like. I am sorry but I will not be going into that, this Git section is already far too long as it is. GLHF (affectionatly).

With your Git set up and ready to go, simply `Clone` your repo down onto your computer. This is essentially making the filing cabinet and desk version in the laborious analogy above.

Now you can actually do the work.

## Making the thing

You should now have a folder somewhere on your PC (wherever you cloned your repo to) called `yourname.github.io`. Open VSCode, and then open that folder.

Assuming we are, for the moment, doing a basic static HTML website, you need only make two files in this base directory: `index.html` and `robots.txt`, and if you are using your own domain, then also a `CNAME` file.

`index.html` is the landing page of your website, this name is standard convention from some time in the cretacious period and should be followed. Put something a little basic in it, like this:

```html
<!DOCTYPE html>
<html>
    <head>
        <title>My Cool Website!</title>
    </head>
    <body>
        <p>Hello World!</p>
    </body>
</html>
```

A short note on HTML in general: all things fall into what are called `elements`, and all elements are made up of `<opening>` and `</closing>` tags, with some fun exceptions like single elements such as `<hr/>` which adds a "horizontal rule", AKA a dividing horizontal line. There is an aggresivly large amount of documentation on HTML in general, and I swear by [W3 schools](https://www.w3schools.com/html/default.asp){:target="_blank"} for my most basic needs. I am not a web developer, and as such I have to lean a lot on these kinds of resources.

Next is `robots.txt`. This is a file *intended* to tell web crawling bots (in the pre-AI sense, google crawlers indexing pages and the like) what to do with your page. My own one simply tells them all the fuck off:

```
User-agent: *
Disallow: /
```

By most accounts, genAI crawlers ignore this, so just add it to the pile of violations they commit.

Finally, if you are using your own domain you just need the `CNAME` file (no file extension), which should look like this:

```
www.your.domain
```

A CNAME file, as I understand it (again, I am not a web developer) is simply a way to map one or more domains to different ports/subdomains at the same IP address. Assuming that did not help at all, it is like attaching a person's name to a particular room number in an apartment building which has a single address. In this case we are just saying that this internet location (`yourname.github.io`) actually prefers to go by `www.your.domain`. I think.

Now simply `commit` these changes to your local repo (that is, put the changes into the filing cabinet), then `push` those changes to `main` (so make the internet version the same as what is in your filing cabinet), and theoretically if you go to `youname.github.io` you should see:

![Your cool website in a web browser](/assets/img/blogs/202612/helloworld/coolwebsite.jpg){:.centered}

The URL should even be your custom domain if you did it right. Congrats! You are webdev now. This type of simple HTML page can be good for setting up basic contact info, or links to your storefronts/socials, or places to put static messages when things get rough, or put memes in the fashion of our ancestors. Perhaps a gif of an animated dancing baby? Or a skull dooting a horn? The sky really is the limit.

## Hard mode: Jekyll

[Jekyll](https://jekyllrb.com/){:target="_blank"}, as the name might suggest, is a handy and frankly pretty cool framework for turning something human-readable and simple to format (markdown), into something hideous to behold, and difficult to control (HTML). Jekyll, Hyde, you get it. It is intended for things that are not *entirely* static; blogs and the like, things that are regularly updated and would be pure suffering if you had to write a whole new HTML document every time you made a new post, but you also do not want to get into the weeds with something like Wordpress.

Basically you grab some software (`ruby`) and intialize it, then pick/copy a template, modify it if you hate yourself, then when you `push` it all to `main`, github will then do the process of turning it into a static html website, then host it as shown above, except now it looks better, is easier to edit with `(S)CSS`, and more pleasing to the eye than black Times New Roman on a white background, depending on who you ask.

I am unsure where this lies, technologically and spritually, between Web 1.0 and where we are today (Web 3.0?) but I consider it a good middle ground between early web simplicity and modern ergonomics.

### Set up the environment

Firstly you will need to setup the basic environment. This is not too hard, but the bad news is if you are on Windows it will be a little tricky. If you are on Linux it will be as tricky as anything else you do. In fact given the may different distros here is the Linux requirments:

- Ruby
- Ruby Gems
- Gems Bundle & Jekyll

Then continue reading this. If you are on Mac I cannot help you. ¯\\\_(ツ)\_/¯

Back to Windows.

Did you know the entire internet pretty much runs on Linux (Unix technically)? Did you know MacOS is also Unix based? Can you guess what Windows is *not* based on? So we will need, first of all, to set up Windows Subsystem Linux, or WSL for short.

WSL is basically a little Linux emulator/virtual machine that runs on Windows, it is very slim and very useful, and also very good at pretending it is not there to begin with.

This is actually quite easy, but will require you to open `powershell` and enter this command, then press enter:

```
wsl --install
```

Not to bad, right? This will take a little while to download and install WSL, and then on your first launch it will do some further initial setup, then after that you should be good to go.

https://www.ruby-lang.org/en/documentation/installation/

but also add `gem "bigdecimal"` to gemfile

wheeee

helpful task function in VSCode

### Get a theme

Jekyll websites come in many different premade themes, made by the community. *This* blog is based on the [Windows 95 theme](https://h01000110.github.io/20170917/windows-95){:target="_blank"} by [h01000110](http://github.com/h01000110){:target="_blank"} which I have heavily modified, if you could not tell. At time of writing that theme has not been updated since 2017 (9 years ago). I would generally recommend using a more recently updated theme; the Jekyll framework and Ruby as a whole regularly recieves updates, and do use a package manager/dependency model, so a lot can change in 9 years. I spent no small amount of time massaging out the age-based kinks of this particular template. Educational to be sure, but not fun for most.

All that said you do not *need* to change anything, but should the urge possess you, start basic; change some CSS rules, reorder some HTML elements. At this time I feel it is important to assure you that you are safe to go really fuck shit up. You can always delete the entire Github repo, or revert to a previous commit, or work in a branch which, again, you can raze if need be. **You cannot break anything in a meaningful way**, and breaking things is the fastest way to learn how they work, in my experience.

I digress. Themes in Jekyll are sort of multi-layered. You can designate a theme in the base `Gemfile` (this page is technically the default `minima` template, but looks nothing like it. In fact I think this template predates Gemfiles altogther) or simply copy the files from an example template, like I did for this one. It is probable there is a divide in methodologies depending on how old a theme you pick (more the fool me).

### Publish

Github and shit

## Extras: RSS and comments

For extra fun, take a swing at adding an RSS feed to your cool new blog. Well, out of the box Jekyll comes with a functional RSS feed now. My template did not, but you will have a perfectly serviceable RSS feed at `yourname.github.io/feed.xml` (or `your.domain/feed.xml`) which anyone can freely subsribe to.

RSS is the original divine form that social media fell from. People can subscribe to it and get notifications when a new post is made. This will let people keep up with your posts without needing to check your site daily, which is generally very useful.

More tricky is setting up comments for your blog posts. By design Jekyll is static; it cannot be updated by visitors and the files that make up the webpage do not change. But it *can* embed little windows into other parts of the internet, and by that scrying glass you can add basic comments to, I do not know, drive enagement or something. For this blog I used Mastodon, the amazing open source, federated microblogging protocol.

Basically, each blog post is linked to a Mastodon post, and so all comments on that post are displayed under the blog post as well. I will not go into specifics, and will lean upon the cop-out of "exercise left to the reader". I will however point you to the [blog post](https://www.fabriziomusacchio.com/blog/2023-07-31-mastodon_blog_comment_system/){:target="_blank"} I followed to get it working. Your biggest problem will be that no one uses Mastodon, but we can hope one day that will change.

## Afterthoughts

