Each week we get a handful of folks that are upset their case is publicly on our website. Some are kind, some are unwell, some are angry. 

The purpose of this document is to write down how we respond to these requests, given that our mission is to make legal data available.

## In General

1. We do not modify or remove court documents without a valid order telling us to do so.

1. If somebody asks, we will usually mark an item in a way that Google and other search engines will remove it from their Search Engine Results Pages (SERP).

1. We usually stay content neutral. If somebody asks for a SERP removal, we don't try to figure out their interest in the case, or what the case is about, we just do it.

1. On rare occasions somebody files a SERP removal request for a popular case. If this happens, we generally decline to do it. (This doesn't usually happen though, because their case is already on a million other websites.)

## The Theory

When responding to requests:

1. Never get personal. Some people will insult, threaten, or attack you. You can tell them it's not helpful, if you like, but do not respond in kind. The goal is to de-escalate. If they say something rude to you, just respond with something like, "We wish Google were faster too, sorry we can't do more."

1. Keep is impersonal. Try to write using "We" statements, since this is a matter of policy. Don't use "I" statements when referring to policy, since "I" statements personalize things in a way that makes *you* their focus, not the policy or the organization.

1. We do occasionally get sued for putting content online. Assume that your communications about this could end up in court (though so far, none have).

## Doing It

This is usually quite easy:

 - For dockets and opinions there's a button you can click the block the page.
 - For oral arguments, you'll need to do it by hand. Using the Django admin, edit the Audio object and the Docket object to set their `blocked` and `date_blocked` fields.

## How it works

Once an item is set as blocked, we:

 - Set the noindex meta HTML tag on the item.
 - Set the noindex HTTP headers on the item.
 - Add an entry to a special sitemap XML file that temporarily lists blocked items.

This is the best we can do for now. The problem is that it requires that we search engines *re-crawl* the blocked pages to learn that they're blocked. This can take a while, unfortunately, but it usually does happen eventually.