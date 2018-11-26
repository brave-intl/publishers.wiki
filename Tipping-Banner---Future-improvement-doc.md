### Tipping Banner - Future improvements 

![](https://i.imgur.com/EwtkFUw.png)

As of November we have closed the majority of items in the Brave Rewards Epic;
the key feature being our new `Tipping Banner` an editor that lets creators style and save their own tipping banners with the following:

* Cover Image
* Logo Image
* Social Media Links
* Headline text
* Descriptive text

Once set, creators have the option to preview their banner as it would appear in the Brave Browser. 

Additionally, creators have the choice to style each of their channel's uniquely, or set one default banner for all of their channels. 
___

The spec's functionality has been achieved, however there is still much to discuss as we prepare this feature for mainstream use, this document will serve as an area to propose and discuss improvements to the Tipping Banner. 

### 1. Editable Tipping Amounts

As it turns out, editable tipping amounts present a privacy concern to creators, if a user of Brave Rewards is to send a distinct tip `ex. 7.5 BAT`, a third party could track that unique amount on the blockchain from the sender to the receiver. 

Currently we are setting default amounts to 1, 5, and 10. Should we remove the area from the editor meant for editing the tip amounts?

### 2. Channel Mode | Default Mode

The design spec calls for a UI where creators toggle to promote a channel banner into the default banner. While the toggle to a default banner is a nice control element, it does seem counterintuitive that a specific channel banner would be made into default. 

Presumably the channel banners would have stylings that pertain to that channel

* It doesn't seem likely that a user would want to make a specific channel banner the default in most cases. 
* If the user wants to set a generic default, he will need to choose a channel to first apply the style to, creating asymmetry.  

It may be cleaner if we provide more of a distinction between channel mode and default mode. 

### 3. Default Cover Image

We have the following triangles-hearts placeholder for our blank banners, Ross has created some nice images for the Brave.com and BAT.org banners (Seen in the first picture in this wiki), would we prefer to use that as our placeholder cover image? Would we prefer some other custom image? 

![](https://i.imgur.com/hCU0dMp.png)

### 4. Aesthetic / Quality 

The modal looks good and fits in well with the current dashboard layout, and I believe the way we are handling images follows industry standards.

It would be great to have some discussion on our social links / text input / tip amounts sections, are we meeting the industry standard for this type of interface? And are there any examples we can reference?

### 5. Mobile Readiness 

This is most likely out of scope for the near term, as we are mainly focused on our desktop users, but it's always a good idea to open this discussion as the web is largely becoming influenced by mobile users. 

Our app would be a perfect test ground for building a Progressive Web Application ([PWA](https://developers.google.com/web/progressive-web-apps/)), and could set some precedent at Brave. 

These technologies are still emerging however, it is a good talking point. 







