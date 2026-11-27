# Extension Testing Report

## Test Case Summary

| Test ID | Requirement | Test Scenario | Evidence |
|---|---|---|---|
| TC-001 | When a site's effective state is On, every page on that site renders in black and white. When it is Off, pages render in color. | Access a site like Wikipedia and click the "Turn on for this site" button through the extension popup. | [Test case 1](testing//TC-001/test%20case%201.gif) |
| TC-002 | The user can apply the filter to all sites, and can override that for any individual site. | 3 sites will be opened - YouTube, Wikipedia, and Reddit. The toggle for "Black and White everywhere" will be flipped to on. Then one site will be set to color (override) and the other sites will remain as is. | [Test case 2](testing/TC-002/test%20case%202.gif) |
| TC-003 | The user can apply the filter to all sites, and can override that for any individual site. | Two sites will be opened, Reddit and YouTube. The global black and white will be toggled to on and an explicit override with set YouTube back to color. This will be done through the popup menu. | [Test case 3](testing/TC-003/test%20case%203.gif) |
| TC-004 | A switch sets the all-sites setting. Sites with an override are unaffected. | The global black and white will be toggled on. Some sites will not have an explicit override set and other sites will have an explicit override. | [Test case 4](testing/TC-004/test%20case%204.gif) |
| TC-005 | The popup shows whether the site's state is “Set for this site only” or “Following the all-sites setting”. When an override exists, a text link “Use all-sites setting” removes it. | The global black and white will be toggled on. Some sites will not have an explicit override set and other sites will have an explicit override. The messaging on the popup will be provided. | [Test case 4](testing/TC-004/test%20case%204.gif) |
| TC-006 | On pages where extensions cannot run, such as about: pages and the add-ons site, the popup shows the callout, "This site cannot be blocked", instead of the site card. The all-sites switch still works. | Normal sites along with firefox-specific sites will be opened. The override cannot be used on firefox specific sites and the global setting toggle only affects normal sites. | [Test case 6](testing/TC-006/test%20case%206.gif) |
| TC-007 | A page context-menu item “Toggle color for this site” does exactly what the popup’s site button does (FR-3). It uses the same logic. | Refer to test case 3. | [Test case 7](testing/TC-007/test%20case%207.gif) |

---

## Test Case Details

### Test ID: TC-001

**Requirement:**  
When a site's effective state is On, every page on that site renders in black and white. When it is Off, pages render in color.

**Test scenario:**  
Access a site like Wikipedia and click the "Turn on for this site" button through the extension popup. 

**Expected result:**  
The current page and all other pages with the same hostname / subdomain will be in black and white.

**Actual result:**  
The page and related pages are in black and white

**Videos:**

![Test case 1](testing//TC-001/test%20case%201.gif)

---

### Test ID: TC-002

**Requirement:**  
The user can apply the filter to all sites, and can override that for any individual site. 

**Test scenario:**  
3 sites will be opened - YouTube, Wikipedia, and Reddit. The toggle for "Black and White everywhere" will be flipped to on. Then one site will be set to color (override) and the other sites will remain as is.

**Expected result:**  
Sites without override will follow the global setting. Sites with an explicit override will follow the override instead of the global setting. 

**Actual result:**  
The sites without explicit overrides followed the global settings and the sites with explicit overrides follow override settings

**Videos:**

![Test case 2](testing/TC-002/test%20case%202.gif)

---

### Test ID: TC-003

**Requirement:**  
The user can apply the filter to all sites, and can override that for any individual site.

**Test scenario:**  
Two sites will be opened, Reddit and YouTube. The global black and white will be toggled to on and an explicit override with set YouTube back to color. This will be done through the popup menu.

**Expected result:**  
THe popup menu will detect the active site and allow the override.

**Actual result:**  
The active site was detected and override activated.

**Videos:**

![Test case 3](testing/TC-003/test%20case%203.gif)

---

### Test ID: TC-004

**Requirement:**  
A switch sets the all-sites setting. Sites with an override are unaffected.

**Test scenario:**  
The global black and white will be toggled on. Some sites will not have an explicit override set and other sites will have an explicit override.

**Expected result:**  
Sites without explicit override will follow the global setting and sites without it will be in color.

**Actual result:**  
Sites without explicit override followed the global setting and sites without it were in color.

**Videos:**

![Test case 4](testing/TC-004/test%20case%204.gif)

---

### Test ID: TC-005

**Requirement:**  
The popup shows whether the site's state is “Set for this site only” or “Following the all-sites setting”. When an override exists, a text link “Use all-sites setting” removes it.

**Test scenario:**  
The global black and white will be toggled on. Some sites will not have an explicit override set and other sites will have an explicit override. The messaging on the popup will be provided.

**Expected result:**  
The site's state is “Set for this site only” or “Following the all-sites setting”. When an override exists, a text link “Use all-sites setting” removes it.

**Actual result:**  
The site's state is “Set for this site only” or “Following the all-sites setting”. When an override exists, a text link “Use all-sites setting” removes the override

**Videos:**

![Test case 4](testing/TC-004/test%20case%204.gif)

---

### Test ID: TC-006

**Requirement:**  
On pages where extensions cannot run, such as about: pages and the add-ons site, the popup shows the callout, "This site cannot be blocked", instead of the site card. The all-sites switch still works.

**Test scenario:**  
Normal sites along with firefox-specific sites will be opened. The override cannot be used on firefox specific sites and the global setting toggle only affects normal sites.

**Expected result:**  
Normal sites stay as is, following either an explicit override or the global setting. Firefox-specific pages are left untouched.

**Actual result:**  
Normal sites followed either the explicit override or the global setting. Firefox-specific pages were left untouched.

**Videos:**

![Test case 6](testing/TC-006/test%20case%206.gif)

---

### Test ID: TC-007

**Requirement:**  
A page context-menu item “Toggle color for this site” does exactly what the popup’s site button does (FR-3). It uses the same logic.

**Test scenario:**  
Refer to test case 3.

**Expected result:**  
Refer to test case 3.

**Actual result:**  
Refer to test case 3.

**Videos:**

![Test case 7](testing/TC-007/test%20case%207.gif)