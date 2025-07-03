# PA: Product and Presentation

> ClarityQuest is a Collaborative Q&A platform, aiming to help you answer all your questions about a wide range of topics while giving you the opportunity to provide knowledge to people in need!

## A9: Product

> Our product is a Collaborative Q&A platform, going by the name of **ClarityQuest**. It allows users to see relevant questions and their respective answers and comments. They are greeted with a home page that displays the Top and Latest questions. Furthermore, they can perform searches to find ones on topics that interest them. In order to post their own questions, post answers/comments and follow questions or tags, users must register in the platform and create their own profile.

### 1. Installation

#### 1.1. Source code

The final version of the source code can be found [here](https://github.com/gablm/feup_lbaw_clarityquest/tree/PA).

#### 2.2. Running the project

The project can be run inside FEUP's network or using VPN by downloading an pre-built image from GitLab's registry. Note that `docker` is required to run the project.

Running the command below will download the latest version of ClarityQuest's image and start it on the background.

```
docker run -d --name lbaw2425 -p 8001:80 gitlab.up.pt:5050/lbaw/lbaw2425/lbaw24125
```

After starting the image, the website can be accessed via [http://localhost:8001](http://localhost:8001).

### 2. Usage

#### 2.1. Administration Credentials

* Administration URL: [https://localhost:8001/admin](https://localhost:8001/admin)

| Email | Password | Username |
|-------|----------|----------|
| admin@clarityquest.com | admin-clarityquest | admin |

#### 2.2. User Credentials

| Type | Email | Password | Username |
|------|-------|----------|----------|
| Basic Account | user@clarityquest.com | user-clarityquest | user |
| Moderator | mod@clarityquest.com | mod-clarityquest | mod |

### 3. Application Help

The website includes contextual help marked by hoverable question marks `[?]`. Hovering over them reveals a short, helpful message. 

![help](https://github.com/user-attachments/assets/17432d65-520d-40c4-8929-1c1ea67e98cf){width=355 height=50}

We also have a Frequently Asked Questions (FAQ) page for more information.

![faq](https://github.com/user-attachments/assets/15024c89-d5f3-48d5-9c82-22faf02c2901){width=603 height=444}

Additionally, when an action fails, an error message or modal will be displayed similar to the examples below:

![error msg](https://github.com/user-attachments/assets/112c2f6f-3cf5-48de-a9da-2fa2ee8c2240){width=336 height=243}

![image](https://github.com/user-attachments/assets/2d295145-1503-4e4d-ae49-11d73059519e){width=348 height=94}

### 4. Input Validation

There are two different instances where input data is validated: client-side and server-side.

Client-side input data is validated by constrains defined in `<input>` or `<textarea>` elements inside `<form>` tags. On submission, their input is validated according to this constraints and a message is show if they aren't fulfilled.

For example, the "Reason" field of the `Report Post` form is limited to 100 characters and it is required, that is, can't be empty. 
```html
<textarea onkeyup="charCounter(this, this, 100)" 
  onkeydown="charCounter(this, this, 100)"
  class="auth focus:outline-none focus:shadow-outline resize-none" 
  rows="3" id="report-reason"
  maxlength="100" name="report-reason" required
  placeholder="Enter the reason here..."></textarea>
```
[Question Page, Report Post - Reason field](https://github.com/gablm/feup_lbaw_clarityquest/blob/PA/src/resources/views/questions/show.blade.php?ref_type=heads#L97)

Trying to click "Report" (submit the form) with an empty reason, the following message is shown:

![image](https://github.com/user-attachments/assets/726c1947-239a-4b6b-a259-203b313c731c){width=342 height=234}

Server-side input data is validated using Laravel `Illuminate`'s Request `validate` function. For the same example used to demonstrate Client-side input validation (submitting a report), the following piece of code is used:
```php
$request->validate([
  'reason' => 'required|string|max:100',
  'id' => 'required|integer|exists:posts,id'
]);
```

This piece of code will return a HTTP code of `500` if the parameters received in the request are not according to the requirements. In this case, both an ID and a Reason are required. The `reason` field must have at maximum 100 characters, matching the limit defined in the `<textarea>` above. The field `id` must be an integer and exist in the table `posts` and column `id`. The `validate` function automatically queries the database and checks if a row that matches this condition exists. 

### 5. Check Accessibility and Usability

The reports related to Accessibility and Usability can be found in the following files:

* [Accessibility Report](https://github.com/gablm/feup_lbaw_clarityquest/blob/PA/docs/Accessibility%20Report.pdf?ref_type=tags)
* [Usability Report](https://github.com/gablm/feup_lbaw_clarityquest/blob/PA/docs/Usability%20Report.pdf?ref_type=tags)

### 6. HTML & CSS Validation

The reports related to validation can be found in the following file:

* [HTML/CSS](https://github.com/gablm/feup_lbaw_clarityquest/blob/PA/docs/HTML%20&%20CSS%20Validation%20Report.pdf?ref_type=tags)

### 7. Revisions to the Project

- Updated OpenAPI with new routes: [Link](https://github.com/gablm/feup_lbaw_clarityquest/blob/PA/docs/a7_openAPI.yaml?ref_type=tags)
- Changes to Database Specification:
  * Addition of a more realistic populate script: [Link](https://github.com/gablm/feup_lbaw_clarityquest/blob/PA/src/database/clarityquest-seed.sql?ref_type=tags#L453)
  * Addition of a table for Password Recovery: [Link](https://github.com/gablm/feup_lbaw_clarityquest/blob/PA/src/database/clarityquest-seed.sql?ref_type=tags#L215)
  * Changes to the Users table: [Link](https://github.com/gablm/feup_lbaw_clarityquest/blob/PA/src/database/clarityquest-seed.sql?ref_type=tags#L82)
    * Added fields: `remember_token`, `google_token`, `x_token`
    * Changed fields: `password` can now be `NULL`
  * Renaming of tables to fit Laravel's Eloquent standards: [Link](https://github.com/gablm/feup_lbaw_clarityquest/blob/PA/src/database/clarityquest-seed.sql?ref_type=tags#L76)
  * Addition of `DELETE` trigger to calculate vote counts when a vote is removed: [Link](https://github.com/gablm/feup_lbaw_clarityquest/src/database/clarityquest-seed.sql?ref_type=tags#L432)
  * Changes to behaviours `ON UPDATE` and `ON DELETE`: [Link 1](https://github.com/gablm/feup_lbaw_clarityquest/PA/src/database/clarityquest-seed.sql?ref_type=tags#L192) [Link 2](https://github.com/gablm/feup_lbaw_clarityquest/blob/PA/src/database/clarityquest-seed.sql?ref_type=tags#L159)
- Changes to User Stories (US):
  * Merged **US37** into **US33**
    * "Highlight" answers is the same as "marking them as correct"
  * Removed **US38**
    * "Highlighting" comments on answers serves no functional purpose apart from adding visual noise to the page.
  * Removed/Merged **US223** into **US218**
    * There were not enough settings available to justify creating a new page separated from the "Edit Profile" page.

### 8. Implementation Details

#### 8.1. Libraries Used

1. **`laravel/sanctum`** (`^3.2`) [Example](https://github.com/gablm/feup_lbaw_clarityquest/blob/main/src/app/Http/Controllers/Auth/OAuthController.php?ref_type=heads#L31)
   - While Laravel includes support for authentication out of the box, Sanctum is an additional library for token-based API authentication.
2. **`laravel/socialite`** (`^5.16`) [Example](https://github.com/gablm/feup_lbaw_clarityquest/blob/main/src/app/Http/Controllers/Auth/OAuthController.php?ref_type=heads#L31)
   - Socialite is not included by default. It must be added for OAuth authentication (Google, Facebook, etc.).
3. **`socialiteproviders/twitter`** (`^4.1`) [Example](https://github.com/gablm/feup_lbaw_clarityquest/blob/main/src/app/Http/Controllers/Auth/OAuthController.php?ref_type=heads#L86)
   - This is a third-party extension of Laravel Socialite specifically for Twitter authentication. Not included in Laravel by default.

#### 8.2. Services Used

1. **`MailTrap`** [Example](https://github.com/gablm/feup_lbaw_clarityquest/blob/main/src/app/Http/Controllers/Auth/RecoveryController.php?ref_type=heads#L48)
   - Allows the simulation of a SMTP server and catches all mails sent by the application. The inbox of sent emails can be seen at:
     * [Mailtrap - Email Delivery Platform](https://mailtrap.io/inboxes/3334219/messages)
     * Login: <USER>
     * Password: <PASSWORD>
2. **`Google Cloud`** [Example](https://github.com/gablm/feup_lbaw_clarityquest/blob/main/src/app/Http/Controllers/Auth/OAuthController.php?ref_type=heads#L31)
   - Provides OAuth authentication services for Google accounts. Required to obtain valid tokens to access Google's APIs.
3. **`X Developer Console`** [Example](https://github.com/gablm/feup_lbaw_clarityquest/blob/main/src/app/Http/Controllers/Auth/OAuthController.php?ref_type=heads#L86)
   - Provides OAuth authentication services for X (formerly Twitter) accounts. Required to obtain valid tokens to access X's APIs to obtain the user's unique ID.

#### 8.3 User Stories

| **User Story** | **Name** | **Module** | **Priority** | **Team Members** | **State** |
|----------------|----------|------------|--------------|------------------|-----------|
| **US01** | Sign-in | M01: Authentication | High | **Gabriel Lima** | 100% |
| **US02** | Sign-up | M01: Authentication | High | **Gabriel Lima** | 100% |
| **US03** | Recover Password | M01: Authentication | High | **Gabriel Lima** | 100% |
| **US04** | Google Account Sign-up | M01: Authentication | Low | **Gabriel Lima** | 100% |
| **US05** | Google Account Sign-in | M01: Authentication | Low | **Gabriel Lima** | 100% |
| **US06** | X Account Sign-up | M01: Authentication | Low | **Gabriel Lima** | 100% |
| **US07** | X Account Sign-in | M01: Authentication | Low | **Gabriel Lima** | 100% |
| **US11** | See Home | M06: Static Pages | High | **Sara Cortez** | 100% |
| **US12** | See About | M06: Static Pages | High | **Sara Cortez** | 100% |
| **US13** | Consult Main Features | M06: Static Pages | High | **Sara Cortez** | 100% |
| **US14** | Consult Contacts | M06: Static Pages | High | **Sara Cortez** | 100% |
| **US15** | Search | M06: Static Pages | High | **Beatriz Ferreira** | 100% |
| **US16** | View Question Details | M02: Q&A | High | **Gabriel Lima** | 100% |
| **US17** | See Latest Questions | M02: Q&A | High | **Sara Cortez** | 100% |
| **US18** | See Top Questions | M02: Q&A | High | **Sara Cortez** | 100% |
| **US19** | Browse by Tag | M02: Q&A | High | **Beatriz Ferreira**, Gabriel Lima | 100% |
| **US110** | Browse by Text | M02: Q&A | High | **Beatriz Ferreira** | 100% |
| **US111** | Browse by Full Match | M02: Q&A | High | **Beatriz Ferreira** | 100% |
| **US112** | Contextual Error Messages | M06: Static Pages | High | **Gabriel Lima**, Sara Cortez | 100% |
| **US113** | Contextual Help | M06: Static Pages | High | **Sara Cortez** | 100% |
| **US114** | Placeholders in Form Inputs | M06: Static Pages | High | **Sara Cortez** | 100% |
| **US115** | View User Profiles | M03: Profiles | High | **Beatriz Ferreira** | 100% |
| **US116** | See FAQs | M06: Static Pages | Low | **Sara Cortez** | 100% |
| **US21** | View Personal Feed | M02: Q&A | High | **Sara Cortez** | 100% |
| **US22** | Post Question | M02: Q&A | High | **Gabriel Lima** | 100% |
| **US23** | Post Answer | M02: Q&A | High | **Gabriel Lima** | 100% |
| **US24** | Vote on Questions | M02: Q&A | High | **Sara Cortez**, Gabriel Lima | 100% |
| **US25** | Vote on Answers | M02: Q&A | High | **Sara Cortez**, Gabriel Lima | 100% |
| **US26** | Comment on Questions | M02: Q&A | High | **Gabriel Lima** | 100% |
| **US27** | Comment on Answers | M02: Q&A | High | **Gabriel Lima** | 100% |
| **US28** | View My Questions | M02: Q&A | High | **Sara Cortez** | 100% |
| **US29** | View My Answers | M02: Q&A | High | **Sara Cortez** | 100% |
| **US210** | Follow Question | M02: Q&A | High | **Sara Cortez**, Gabriel Lima | 100% |
| **US211** | Follow Tags | M02: Q&A | High | **Sara Cortez**, Gabriel Lima | 100% |
| **US212** | Edit Answer | M02: Q&A | High | **Gabriel Lima** | 100% |
| **US213** | Delete Answer | M02: Q&A | High | **Gabriel Lima** | 100% |
| **US214** | Edit Comment | M02: Q&A | High | **Gabriel Lima** | 100% |
| **US215** | Delete Comment | M02: Q&A | High | **Gabriel Lima** | 100% |
| **US216** | Get Notifications When Voted | M04: Notifications | High | **Beatriz Ferreira** | 100% |
| **US217** | Get Notifications When Answered | M04: Notifications | High | **Beatriz Ferreira** | 100% |
| **US218** | Edit Profile | M03: Profiles | High | **Sara Cortez** | 100% |
| **US219** | Profile Picture Support | M03: Profiles | High | **Sara Cortez** | 100% |
| **US220** | View Personal Notifications | M04: Notifications | High | **Beatriz Ferreira** | 100% |
| **US221** | Delete Account | M03: Profiles | High | **Sara Cortez** | 100% |
| **US222** | View Personal Profile | M03: Profiles | High | **Sara Cortez** | 100% |
| **US223** | Edit Settings | M03: Profiles | Low | (Removed/Merged into **US218**) | 0% |
| **US224** | Report Content | M05: User Administration | Low | **Gabriel Lima** | 100% |
| **US225** | Badges | M03: Profiles | Low | **Sara Cortez** | 100% |
| **US31** | Edit Question | M02: Q&A | High | **Gabriel Lima**, Sara Cortez | 100% |
| **US32** | Delete Question | M02: Q&A | High | **Gabriel Lima** | 100% |
| **US33** | Mark Answers as Correct | M02: Q&A | High | **Sara Cortez** | 100% |
| **US34** | Edit Question Tags | M02: Q&A | High | **Sara Cortez** | 100% |
| **US35** | Notifications for Votes | M04: Notifications | High | **Beatriz Ferreira** | 100% |
| **US36** | Get Notifications for Answers | M04: Notifications | High | **Beatriz Ferreira** | 100% |
| **US37** | Highlight Answers | M02: Q&A | Low | (Merged into **US33**) | 0% |
| **US38** | Highlight Comments on Answers | M02: Q&A | Low | (Removed) | 0% |
| **US41** | Delete Comments | M02: Q&A | High | **Gabriel Lima** | 100% |
| **US42** | Edit Question Tags | M02: Q&A | Medium | **Sara Cortez** | 100% |
| **US43** | Manage Content Reports | M05: User Administration | Low | **Gabriel Lima** | 100% |
| **US51** | Delete Answers | M02: Q&A | High | **Gabriel Lima** | 100% |
| **US52** | Remove Questions | M02: Q&A | High | **Gabriel Lima** | 100% |
| **US53** | Delete Account | M03: Profiles | High | **Sara Cortez** | 100% |
| **US54** | Block/Unblock User Accounts | M05: User Administration | High | **Gabriel Lima** | 100% |
| **US55** | Manage Tags | M05: User Administration | High | **Sara Cortez** | 100% |
| **US56** | Administrator Accounts | M05: User Administration | High | **Gabriel Lima** | 100% |
| **US57** | Administer User Accounts | M05: User Administration | High | **Gabriel Lima** | 100% |
| **US58** | Create User Accounts | M05: User Administration | High | **Gabriel Lima** | 100% |

---

## A10: Presentation

### 1. Product presentation

Our product is a Collaborative Q&A platform, going by the name of **ClarityQuest**. Unauthenticated users are able to see the questions that are posted, as well as their respective answers and comments, and are also able to perform searches. In our platform, users are able to search for questions, based on their respective title, tags and user profiles, based on their username. 

After authentication, users can access their very own profile which contains all of their posts and usage metrics (post number, amount of upvotes, etc.). They can now post questions, answers and comments and will get notifications for interactions on their posts. Furthermore, they can follow specific questions and tags that interest them. They can also view other user's profiles. Alongside regular users, there's also Moderators and Administrators, that can perform special tasks in order to regulate the platform's content. 

### 2. Video presentation

The video presentation can be found on YouTube [here](https://www.youtube.com/watch?v=whJu7bRkAS4).

Below is an image previewing the first frame of the video:

![video preview](https://github.com/user-attachments/assets/e6486ec2-51d1-4c5b-aec7-b7587fe86adb){width=60%}

---

## Revision history

Changes made to the previous submission (EAP):

1. Changed User Stories (US):
  * Merged **US37** into **US33**
    * "Highlight" answers is the same as "marking them as correct"
  * Removed **US38**
    * "Highlighting" comments on answers serves no functional purpose apart from adding visual noise to the page.
  * Removed/Merged **US223** into **US218**
    * There were not enough settings available to justify creating a new page separated from the "Edit Profile" page.

2. Addition of a table for Password Recovery
3. Addition of `DELETE` trigger to calculate vote counts when a vote is removed.

---

GROUP24125, 22/12/2024

* Gabriel Lima, up202206693@up.pt (editor)
* Sara Cortez, up202205636@up.pt
* Beatriz Ferreira, up202205612@up.pt