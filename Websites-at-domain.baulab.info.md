Each of our projects that is getting ready for publication should have a website at [projectname].baulab.info.  For a few examples, see [https://rome.baulab.info/](https://rome.baulab.info/), [https://erasing.baulab.info/](https://erasing.baulab.info/), or [https://finetuning.baulab.info/](https://finetuning.baulab.info/).

The website should give an easy-to-read overview of the project, generously illustrated with figures, and should link to the paper (when written), any code (when available), and models and data to enable readers to reproduce the results.  The website should also explain and link to related work, and it should explain how to cite the project, including explicit citation text and a detailed bibtex entry.

You can copy the standard format from the previous examples.

## How to push to your subdomain.

To post a new website at https://yourdomain.baulab.info/, you should do the following
 1. Create a project for the website on github.  It should contain all the website content inside the "public/" subdirectory, including an index.html page there.  See https://github.com/davidbau/unifiedweb as an example. (Make sure to update your Makefile to use "public/" as well)
 2. Make sure David has your github username so that he can add you to the whitelist of github users who can push new domains to the baulab website.  Alternately, ask David to clone your project so it's under the 'github.com/davidbau'.
 3. In your github project, set up a webhook with the following configuration, then push a change.  Your website should show up.
```
Payload URL:
   https://[yourdomain].baulab.info/push
Content type:
   application/x-www-form-urlencoded
Secret:
   [Ask david]
SSL verification:
   enable
Which events?
   Just the push event
Active
```
 4. You can update the website at any time by pushing again.

## Technical notes

The baulab.info website is hosted with Google Compute Engine, so that it has high availability and can withstand spikes in traffic.  But it's only for static content. If you have a dynamic web demo you want to run, you need to use another solution; for example, you could create a custom [subdomain at Khoury on baulab.us](Websites-at-domain.baulab.us).