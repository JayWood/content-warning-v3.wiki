**Q:** It's broken, can you fix it?   
**A:** Nope, provide more information, or read deeper into the FAQ's

**Q:** I'm still seeing the dialog even after I clicked exit/enter   
**A:** If your browser does not have cookies enabled, the plugin will not remember you.

**Q:** I installed your plugin, but it's not working.   
**A:** Verify your theme has the `wp_head` and `wp_footer` tags, without these, the plugin will not function

**Q:** I set the cookie time to 0, but I don't see the dialog when I change the page.   
**A:** Cookies are set to session life if a time of 0 is set. Which means you will have that cookie until you close that **window**. Tabbed browsers are not immune to this. You **must** close the window to drop any session cookies.

**Q(s):**
* It's partially working, ie: overlay shows up, but no dialog
* Dialog mis-aligned, out of shape, etc...

**A:** This is usually due to either A.) improperly setup CSS/theme or B.) broken javascript elsewhere on the page.  I can only suggest you [open an issue](https://github.com/JayWood/content-warning-v3/issues) and provide a screenshot of your debug console.