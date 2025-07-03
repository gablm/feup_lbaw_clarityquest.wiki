# EBD: Database Specification Component

> ClarityQuest is a Collaborative Q&A platform, aiming to help you answer all your questions about a wide range of topics while giving you the opportunity to provide knowledge to people in need!

## A4: Conceptual Data Model

> The UML diagram for _Database Conceptual Model_ aims to visually represent data entities and their relationships in the ClarityQuest Q&A platform, helping our team to understand and align the database structure with project requirements.

### 1. Class diagram

![Class Diagram](uploads/288fbf9a474891a3da962646f993b7dc/Untitled.png)

_Figure 1: Class Diagram_

---

## A5: Relational Schema, validation and schema refinement

> The goal of the _Database Relational Schema Artifact_ is to establish structured relationships between entities, such as users and posts, ensuring data integrity and efficient querying within the ClarityQuest Q&A platform.

### 1. Relational Schema

| Relation reference | Relation Compact Notation |
|--------------------|---------------------------|
| R01 | user(<ins>id</ins>, username **UK NN**, email **UK NN**, name **NN**, hashed_pw **NN**, profile_pic, bio, created_at **NN DF** Now, role **NN DF** ‘REGULAR’ **CK** role **IN** Permission) |
| R02 | post(<ins>id</ins>, text **NN**, created_at **NN DF** Now, /votes **DF** 0, user_id → user) |
| R03 | question(<ins>id</ins> → post, title **NN**) |
| R04 | answer(<ins>id</ins> → post, question_id → question, correct **DF** FALSE) |
| R05 | comment(<ins>id</ins> → post, post_id → post) |
| R06 | vote(<ins>user_id</ins> → user, <ins>post_id</ins> → post, positive) |
| R07 | medals(<ins>user_id</ins> → user, /posts_upvotes **DF** 0, /posts_created **DF** 0, /questions_created **DF** 0, /answers_posted **DF** 0) |
| R08 | report(<ins>id</ins>, reason **NN**, created_at **NN DF** Now, user_id → user **NN**, post_id → post **NN**) |
| R09 | tag(<ins>id</ins>, name **NN**, create_at **NN DF** Now) |
| R10 | post_tag(<ins>post_id</ins> → post, <ins>tag_id</ins> → tag) |
| R11 | follow_tag(<ins>user_id</ins> → user, <ins>tag_id</ins> → tag) |
| R12 | follow_question(<ins>user_id</ins> → user, <ins>question_id</ins> → question) |
| R13 | notification(<ins>id</ins>, receiver -\> user **NN**, description, type **NN DF** ‘Other’ **CK** type **IN** NotificationType, sent_at **NN DF** Now) |
| R14 | notification_post(<ins>notification_id</ins> → notification, <ins>post_id</ins> → post) |
| R15 | notification_user(<ins>notification_id</ins> → notification, <ins>user_id</ins> → user) |
| R16 | edition(<ins>id</ins>, old_title, new_title, old **NN**, new **NN**, made_at **NN DF** Now, post_id → post **NN**) |

Legend:

- UK = UNIQUE KEY
- NN = NOT NULL
- DF = DEFAULT
- CK = CHECK

### 2. Domains

| Domain Name | Domain Specification |
|-------------|----------------------|
| Now | TIMESTAMP DEFAULT NOW() |
| NotificationType | ENUM (‘RESPONSE’, ‘REPORT’, ‘FOLLOW’, ‘MENTION’, ‘OTHER’) |
| Permission | ENUM (‘BLOCKED’, ‘REGULAR’, ‘MODERATOR’, ‘ADMIN’) |

### 3. Schema validation

| **TABLE R01** | user |
|---------------|------|
| **Keys** | { id }, { username }, { email } |
| **Functional Dependencies:** |  |
| FD0101 | { id } → {email, username, email, name, hashed_pw, profile_pic, bio, created_at, role, votes} |
| FD0102 | { username } → {id, email, name, hashed_pw, profile_pic, bio, created_at, role, votes} |
| FD0103 | { email } → {id, username, name, hashed_pw, profile_pic, bio, created_at, role, votes} |
| **Normal Form** | BCNF |

| **TABLE R02** | post |
|---------------|------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD0201 | { id } → {text, created_at, votes, user_id} |
| **Normal Form** | BCNF |

| **TABLE R03** | question |
|---------------|----------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD0301 | { id } → {title} |
| **Normal Form** | BCNF |

| **TABLE R04** | question |
|---------------|----------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD0401 | { id } → {question_id, correct} |
| **Normal Form** | BCNF |

| **TABLE R05** | comment |
|---------------|---------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD0501 | { id } → {post_id} |
| **Normal Form** | BCNF |

| **TABLE R06** | vote |
|---------------|------|
| **Keys** | { user_id, post_id } |
| **Functional Dependencies:** |  |
| FD0601 | { user_id, post_id } → {positive} |
| **Normal Form** | BCNF |

| **TABLE R07** | medals |
|---------------|--------|
| **Keys** | { user_id } |
| **Functional Dependencies:** |  |
| FD0701 | { user_id } → {posts_upvotes, posts_created, questions_created, answers_posted} |
| **Normal Form** | BCNF |

| **TABLE R08** | report |
|---------------|--------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD0801 | { id } → {reason, created_at, user_id, post_id} |
| **Normal Form** | BCNF |

| **TABLE R09** | tag |
|---------------|-----|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD0901 | { id } → {name, created_at} |
| **Normal Form** | BCNF |

| **TABLE R10** | post_tag |
|---------------|----------|
| **Keys** | { post_id, tag_id } |
| **Functional Dependencies:** | _None_ |
| **Normal Form** | BCNF |

| **TABLE R11** | follow_tag |
|---------------|------------|
| **Keys** | { user_id, tag_id } |
| **Functional Dependencies:** | _None_ |
| **Normal Form** | BCNF |

| **TABLE R12** | follow_question |
|---------------|-----------------|
| **Keys** | { user_id, question_id } |
| **Functional Dependencies:** | _None_ |
| **Normal Form** | BCNF |

| **TABLE R13** | notification |
|---------------|--------------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD1301 | { id } → {receiver, description, type, sent_at} |
| **Normal Form** | BCNF |

| **TABLE R14** | notification_post |
|---------------|-------------------|
| **Keys** | { notification_id, post_id } |
| **Functional Dependencies:** | _None_ |
| **Normal Form** | BCNF |

| **TABLE R15** | notification_user |
|---------------|-------------------|
| **Keys** | { notification_id, user_id } |
| **Functional Dependencies:** | _None_ |
| **Normal Form** | BCNF |

| **TABLE R16** | edition |
|---------------|---------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD1601 | { id } → {old, new, made_at, post_id} |
| **Normal Form** | BCNF |

All relations are in the Boyce-Codd Normal Form given the way they were represented in the [UML](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24125/-/wikis/ebd#1-class-diagram). This means the relation schema is also in BCNF and no relations need to be normalised.

---

## A6: Indexes, triggers, transactions and database population

> The goal of this artifact is to establish a database schema that can ensure data integrity, efficiently execute queries, and facilitate complex calculations necessary for data retrieval.

### 1. Database Workload

| **Relation reference** | **Relation Name** | **Order of magnitude** | **Estimated growth** |
|------------------------|-------------------|------------------------|----------------------|
| R01 | user | 10k | 10/day |
| R02 | post | 80k | 40/day |
| R03 | question | 20k | 20/day |
| R04 | answer | 30k | 30/day |
| R05 | comment | 30k | 30/day |
| R06 | vote | 40k | /day |
| R07 | medals | 20k | 20/day |
| R08 | report | 300 | 3/day |
| R09 | tag | 50 | 1/day |
| R10 | post_tag | 80k | 60/day |
| R11 | follow_tag | 20k | 5/day |
| R12 | follow_question | 30k | 15/day |
| R13 | notification | 50k | 50/day |
| R14 | notification_post | 30k | 30/day |
| R15 | notification_user | 5k | 5/day |
| R16 | edition | 10k | 10/day |

### 2. Proposed Indices

#### 2.1. Performance Indices

<table>
<tr>
<th>

**Index**
</th>
<th>IDX01</th>
</tr>
<tr>
<td>

**Relation**
</td>
<td>Post</td>
</tr>
<tr>
<td>

**Attribute**
</td>
<td>user_id</td>
</tr>
<tr>
<td>

**Type**
</td>
<td>Hash</td>
</tr>
<tr>
<td>

**Cardinality**
</td>
<td>Medium</td>
</tr>
<tr>
<td>

**Clustering**
</td>
<td>No</td>
</tr>
<tr>
<td>

**Justification**
</td>
<td>Table ‘Post” contains all of the posts on the database. On a user’s own profile, they will be able to see all of the things they posted, so it is relevant to use an index in this case. Since this always deals with a specific user, only exact match search is done, so a Hash type index is the ideal choice.</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

```pgsql
CREATE INDEX user_post ON Post USING hash (user_id);
```
</td>
</tr>
</table>

<table>
<tr>
<th>

**Index**
</th>
<th>IDX02</th>
</tr>
<tr>
<td>

**Relation**
</td>
<td>Answer</td>
</tr>
<tr>
<td>

**Attribute**
</td>
<td>question_id</td>
</tr>
<tr>
<td>

**Type**
</td>
<td>Hash</td>
</tr>
<tr>
<td>

**Cardinality**
</td>
<td>Medium</td>
</tr>
<tr>
<td>

**Clustering**
</td>
<td>No</td>
</tr>
<tr>
<td>

**Justification**
</td>
<td>Table “Answer” contains all of the answers on the database. When someone enters a “Question Page” all of the answers relating to that specific question need to be displayed. So using an index to look for all of the answers relating to a specific question_id would be relevant in this case. Once again, we opt for Hash, since this is also an exact match search, and there’s no need for range search or clustering.</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

```pgsql
CREATE INDEX answer_question ON ANSWER USING hash (question_id);
```
</td>
</tr>
</table>

#### 2.2. Full-text Search Indices

<table>
<tr>
<th>

**Index**
</th>
<th>IDX11</th>
</tr>
<tr>
<td>

**Relation**
</td>
<td>Users</td>
</tr>
<tr>
<td>

**Attribute**
</td>
<td>name</td>
</tr>
<tr>
<td>

**Type**
</td>
<td>GIN</td>
</tr>
<tr>
<td>

**Clustering**
</td>
<td>No</td>
</tr>
<tr>
<td>

**Justification**
</td>
<td>Provides full-text search features to look for users based on their name. These searches can be done by users in order to find other platform members. The Index type is GIN because it is highly efficient for textual data.</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

```pgsql
-- Add column to Users to store computed ts_vector.
ALTER TABLE Users
ADD COLUMN tsvectors TSVECTOR;

-- Create a function to automatically update ts_vectors for Users.
CREATE FUNCTION users_search_update() RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        NEW.tsvectors = setweight(to_tsvector('english', NEW.name), 'A');
    END IF;
    IF TG_OP = 'UPDATE' THEN
        IF (NEW.name <> OLD.name) THEN
            NEW.tsvectors = setweight(to_tsvector('english', NEW.name), 'A');
        END IF;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Create a trigger before insert or update on Users.
CREATE TRIGGER users_search_update
BEFORE INSERT OR UPDATE ON Users
FOR EACH ROW
EXECUTE PROCEDURE users_search_update();

-- Create a GIN index for ts_vectors in Users.
CREATE INDEX name_search ON Users USING GIN (tsvectors);
```
</td>
</tr>
</table>

<table>
<tr>
<th>

**Index**
</th>
<th>IDX12</th>
</tr>
<tr>
<td>

**Relation**
</td>
<td>Question</td>
</tr>
<tr>
<td>

**Attribute**
</td>
<td>title</td>
</tr>
<tr>
<td>

**Type**
</td>
<td>GIN</td>
</tr>
<tr>
<td>

**Clustering**
</td>
<td>No</td>
</tr>
<tr>
<td>

**Justification**
</td>
<td>Provides the ability to look through questions based on their title. This is relevant if users are looking for questions that are related to a certain theme. GIN is good for partial text search which is common when searching up something like titles.</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

```pgsql
-- Add column to Question to store computed ts_vector.
ALTER TABLE Question
ADD COLUMN tsvectors TSVECTOR;

-- Create a function to automatically update ts_vectors for Questions.
CREATE FUNCTION questions_search_update() RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        NEW.tsvectors = setweight(to_tsvector('english', NEW.title), 'A');
    END IF;
    IF TG_OP = 'UPDATE' THEN
        IF (NEW.title <> OLD.title) THEN
            NEW.tsvectors = setweight(to_tsvector('english', NEW.title), 'A');
        END IF;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Create a trigger before insert or update on Question.
CREATE TRIGGER questions_search_update
BEFORE INSERT OR UPDATE ON Question
FOR EACH ROW
EXECUTE PROCEDURE questions_search_update();

CREATE INDEX title_search ON Question USING GIN (tsvectors);
```
</td>
</tr>
</table>

### 3. Triggers

<table>
<tr>
<th>

**Trigger**
</th>
<th>TRIGGER01</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>Updates the total amount of votes for a post.</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

```pgsql
CREATE OR REPLACE FUNCTION update_post_votes()
RETURNS TRIGGER AS $$
BEGIN
    UPDATE Post
    SET votes = (SELECT COUNT(*) FROM Vote WHERE post_id = NEW.post_id AND positive = TRUE) -
                (SELECT COUNT(*) FROM Vote WHERE post_id = NEW.post_id AND positive = FALSE)
    WHERE id = NEW.post_id;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_update_post_votes
AFTER INSERT OR UPDATE ON Vote
FOR EACH ROW
EXECUTE FUNCTION update_post_votes();
```
</td>
</tr>
</table>

<table>
<tr>
<th>

**Trigger**
</th>
<th>TRIGGER02</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>Updates the total amount of upvotes a user has done. This is used to calculate the medals a user has unlocked.</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

```pgsql
CREATE OR REPLACE FUNCTION update_medals_posts_upvotes()
RETURNS TRIGGER AS $$
BEGIN
    UPDATE Medals
    SET posts_upvotes = (SELECT COUNT(*) FROM Vote WHERE user_id = NEW.user_id AND positive = TRUE)
    WHERE user_id = NEW.user_id;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_update_medals_posts_upvotes
AFTER INSERT OR UPDATE ON Vote
FOR EACH ROW
EXECUTE FUNCTION update_medals_posts_upvotes();
```
</td>
</tr>
</table>

<table>
<tr>
<th>

**Trigger**
</th>
<th>TRIGGER03</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>Updates the total amount of posts a user has created. This is used to calculate the medals a user has unlocked.</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

```pgsql
CREATE OR REPLACE FUNCTION update_medals_posts_created()
RETURNS TRIGGER AS $$
BEGIN
    UPDATE Medals
    SET posts_created = (SELECT COUNT(*) FROM Post WHERE user_id = NEW.user_id)
    WHERE user_id = NEW.user_id;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_update_medals_posts_created
AFTER INSERT ON Post
FOR EACH ROW
EXECUTE FUNCTION update_medals_posts_created();
```
</td>
</tr>
</table>

<table>
<tr>
<th>

**Trigger**
</th>
<th>TRIGGER04</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>Updates the total amount of questions a user has created. This is used to calculate the medals a user has unlocked.</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

```pgsql
CREATE OR REPLACE FUNCTION update_medals_questions_created()
RETURNS TRIGGER AS $$
DECLARE
    user_id2 INTEGER;
BEGIN
    SELECT user_id INTO user_id2
    FROM Post
    WHERE id = NEW.id;

    UPDATE Medals
    SET questions_created = (SELECT COUNT(*) FROM Question WHERE id IN (SELECT id FROM Post WHERE user_id = user_id2))
    WHERE user_id = user_id2;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_update_medals_questions_created
AFTER INSERT ON Question
FOR EACH ROW
EXECUTE FUNCTION update_medals_questions_created();
```
</td>
</tr>
</table>

<table>
<tr>
<th>

**Trigger**
</th>
<th>TRIGGER05</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>Updates the total amount of answers a user has created. This is used to calculate the medals a user has unlocked.</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

```pgsql
CREATE OR REPLACE FUNCTION update_medals_answers_posted()
RETURNS TRIGGER AS $$
DECLARE
    user_id2 INTEGER;
BEGIN
    SELECT user_id INTO user_id2
    FROM Post
    WHERE id = NEW.id;

    UPDATE Medals
    SET answers_posted = (SELECT COUNT(*) FROM Answer WHERE id IN (SELECT id FROM Post WHERE user_id = user_id2))
    WHERE user_id = user_id2;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_update_medals_answers_posted
AFTER INSERT ON Answer
FOR EACH ROW
EXECUTE FUNCTION update_medals_answers_posted();
```
</td>
</tr>
</table>

### 4. Transactions

<table>
<tr>
<th>Transaction</th>
<th>TRAN01</th>
</tr>
<tr>
<td>Description</td>
<td>Insert a new question with its associated post.</td>
</tr>
<tr>
<td>Justification</td>
<td>The transaction needs REPEATABLE READ to ensure consistency during the two related inserts. Since we're creating a post first and using its ID for the question, we need to guarantee both operations complete atomically.</td>
</tr>
<tr>
<td>Isolation level</td>
<td>REPEATABLE READ</td>
</tr>
<tr>
<td>

`SQL Code`
</td>
<td>

```pgsql
BEGIN TRANSACTION;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

INSERT INTO Post (text, user_id) VALUES ($text, $user_id) RETURNING id INTO new_post_id;

INSERT INTO Question (title, post_id) VALUES ($title, $new_post_id) RETURNING id INTO new_question_id;

END TRANSACTION;
```
</td>
</tr>
</table>

<table>
<tr>
<th>Transaction</th>
<th>TRAN02</th>
</tr>
<tr>
<td>Description</td>
<td>Insert a new answer with its associated post.</td>
</tr>
<tr>
<td>Justification</td>
<td>The transaction needs REPEATABLE READ to ensure consistency during the two related inserts. Since we're creating a post first and using its ID for the answer, we need to guarantee both operations complete atomically.</td>
</tr>
<tr>
<td>Isolation level</td>
<td>REPEATABLE READ</td>
</tr>
<tr>
<td>

`SQL Code`
</td>
<td>

```pgsql
BEGIN TRANSACTION;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

INSERT INTO Post (text, user_id)
VALUES ($text, $user_id)
RETURNING id INTO new_post_id;

INSERT INTO Answer (post_id, question_id)
VALUES (new_post_id, $question_id); 

END TRANSACTION;
```
</td>
</tr>
</table>

<table>
<tr>
<th>Transaction</th>
<th>TRAN03</th>
</tr>
<tr>
<td>Description</td>
<td>Insert a new comment with its associated post.</td>
</tr>
<tr>
<td>Justification</td>
<td>The transaction needs REPEATABLE READ to ensure consistency during the two related inserts. Since we're creating a post first and using its ID for the comment, we need to guarantee both operations complete atomically.</td>
</tr>
<tr>
<td>Isolation level</td>
<td>REPEATABLE READ</td>
</tr>
<tr>
<td>

`SQL Code`
</td>
<td>

```psql
BEGIN TRANSACTION;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

INSERT INTO Post (text, user_id) VALUES ($text, $user_id) RETURNING id INTO new_post_id;

INSERT INTO Comment(post_id, question_id) VALUES (new_post_id, $question_id);

END TRANSACTION;
```
</td>
</tr>
</table>

<table>
<tr>
<th>Transaction</th>
<th>TRAN04</th>
</tr>
<tr>
<td>Description</td>
<td>Saves a vote on a question, answer or comment.</td>
</tr>
<tr>
<td>Justification</td>
<td>The transaction needs REPEATABLE READ to ensure consistency during the insert and the update if insert is unsuccessful.</td>
</tr>
<tr>
<td>Isolation level</td>
<td>REPEATABLE READ</td>
</tr>
<tr>
<td>

`SQL Code`
</td>
<td>

```pgsql
BEGIN TRANSACTION;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

INSERT INTO Vote (user_id, post_id, positive)
VALUES ($user_id, $post_id, $positive)
ON CONFLICT (user_id, post_id) 
DO UPDATE SET positive = EXCLUDED.positive;

END TRANSACTION;
```
</td>
</tr>
</table>

<table>
<tr>
<th>Transaction</th>
<th>TRAN05</th>
</tr>
<tr>
<td>Description</td>
<td>Change the contents of a answer/comment.</td>
</tr>
<tr>
<td>Justification</td>
<td>As there is a need to obtain the current content using a select statement and save it later in the Edition table, the transaction must be REPEATABLE READ which ensures consistency between the select, update and insert operations.</td>
</tr>
<tr>
<td>Isolation level</td>
<td>REPEATABLE READ</td>
</tr>
<tr>
<td>

`SQL Code`
</td>
<td>

```pgsql
BEGIN TRANSACTION;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

SELECT text AS old_text FROM Post WHERE id = $post_id;

UPDATE Post SET text = $new_text, updated_at = NOW() WHERE id = $post_id AND user_id = $user_id;

INSERT INTO Edition(post_id, old, new) VALUES ($post_id, $old_text, $new_text);

END TRANSACTION;
```
</td>
</tr>
</table>

<table>
<tr>
<th>Transaction</th>
<th>TRAN06</th>
</tr>
<tr>
<td>Description</td>
<td>Change question title and/or content</td>
</tr>
<tr>
<td>Justification</td>
<td>As there is a need to obtain the current content and the current title using a select statement and save it later in the Edition table (which represent a history of changes), the transaction must be REPEATABLE READ which ensures consistency between the select, update and insert operations.</td>
</tr>
<tr>
<td>Isolation level</td>
<td>REPEATABLE READ</td>
</tr>
<tr>
<td>

`SQL Code`
</td>
<td>

```pgsql
BEGIN TRANSACTION;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

IF $new_email IS NOT NULL THEN
	SELECT text AS old_text FROM Post
	WHERE id = $post_id;

	UPDATE Post
	SET text = $new_text, updated_at = NOW()
	WHERE id = $post_id AND user_id = $user_id;
END IF;

IF $new_title IS NOT NULL THEN
	SELECT text AS old_title FROM Question
	WHERE id = $post_id;

	UPDATE Question
	SET  title = $new_title
	WHERE id = $post_id;
END IF;

INSERT INTO Edition(post_id, old_title, new_title, old, new)
VALUES ($post_id, $old_title, $new_title, $old_text, $new_text);

END TRANSACTION;
```
</td>
</tr>
</table>

<table>
<tr>
<th>Transaction</th>
<th>TRAN07</th>
</tr>
<tr>
<td>Description</td>
<td>Deletes an answer and any associated relations.</td>
</tr>
<tr>
<td>Justification</td>
<td>The transaction need REPEATABLE READ to ensure consistency while deleting an answer and its associated post and relations.</td>
</tr>
<tr>
<td>Isolation level</td>
<td>REPEATABLE READ</td>
</tr>
<tr>
<td>

`SQL Code`
</td>
<td>

```pgsql
BEGIN TRANSACTION;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

DELETE FROM Answer WHERE post_id = $post_id AND EXISTS ( SELECT 1 FROM Post WHERE id = $post_id AND user_id = $user_id );

END TRANSACTION;
```
</td>
</tr>
</table>

<table>
<tr>
<th>Transaction</th>
<th>TRAN08</th>
</tr>
<tr>
<td>Description</td>
<td>Deletes a comment and any associated relations.</td>
</tr>
<tr>
<td>Justification</td>
<td>The transaction need REPEATABLE READ to ensure consistency while deleting a comment and its associated post and relations.</td>
</tr>
<tr>
<td>Isolation level</td>
<td>REPEATABLE READ</td>
</tr>
<tr>
<td>

`SQL Code`
</td>
<td>

```pgsql
BEGIN TRANSACTION;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

DELETE FROM Comment
WHERE post_id = $post_id AND EXISTS (
    SELECT 1 FROM Post WHERE id = $post_id AND user_id = $user_id
);

END TRANSACTION;
```
</td>
</tr>
</table>

<table>
<tr>
<th>Transaction</th>
<th>TRAN09</th>
</tr>
<tr>
<td>Description</td>
<td>Updates one or more fields of a user.</td>
</tr>
<tr>
<td>Justification</td>
<td>Considering updating one or more fields involves various sequential operations, using REPEATABLE READ is essential to ensure consistency while editing user profile details.</td>
</tr>
<tr>
<td>Isolation level</td>
<td>REPEATABLE READ</td>
</tr>
<tr>
<td>

`SQL Code`
</td>
<td>

```pgsql
BEGIN TRANSACTION;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

IF $new_name IS NOT NULL THEN
    UPDATE Users
    SET name = $new_name, updated_at = NOW()
    WHERE id = $user_id;
END IF;

IF $new_email IS NOT NULL THEN
    UPDATE Users
    SET email = $new_email, updated_at = NOW()
    WHERE id = $user_id;
END IF;

IF $new_bio IS NOT NULL THEN
    UPDATE Users
    SET bio = $new_bio, updated_at = NOW()
    WHERE id = $user_id;
END IF;

IF $new_hashed_password IS NOT NULL THEN
    UPDATE Users
    SET hashed_password = $new_hashed_password, updated_at = NOW()
    WHERE id = $user_id;
END IF;

END TRANSACTION;
```
</td>
</tr>
</table>

<table>
<tr>
<th>Transaction</th>
<th>TRAN10</th>
</tr>
<tr>
<td>Description</td>
<td>Deletes a user and any associated relations.</td>
</tr>
<tr>
<td>Justification</td>
<td>The transaction need REPEATABLE READ to ensure consistency while deleting a user and its associated post and relations.</td>
</tr>
<tr>
<td>Isolation level</td>
<td>REPEATABLE READ</td>
</tr>
<tr>
<td>

`SQL Code`
</td>
<td>

```pgsql
BEGIN TRANSACTION;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

DELETE FROM Users WHERE id = $1;

END TRANSACTION;
```
</td>
</tr>
</table>

<table>
<tr>
<th>Transaction</th>
<th>TRAN11</th>
</tr>
<tr>
<td>Description</td>
<td>Deletes a question and any associated relations.</td>
</tr>
<tr>
<td>Justification</td>
<td>The transaction need REPEATABLE READ to ensure consistency while deleting a question and its associated post and relations.</td>
</tr>
<tr>
<td>Isolation level</td>
<td>REPEATABLE READ</td>
</tr>
<tr>
<td>

`SQL Code`
</td>
<td>

```pgsql
BEGIN TRANSACTION;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

DELETE FROM Question WHERE question_id = $1;

END TRANSACTION;
```
</td>
</tr>
</table>

<table>
<tr>
<th>Transaction</th>
<th>TRAN12</th>
</tr>
<tr>
<td>Description</td>
<td>Marks an answer as correct and un-marks the previously correct one if any.</td>
</tr>
<tr>
<td>Justification</td>
<td>Using REPEATABLE READ ensures consistency while marking an answer as correct and unmarking others.</td>
</tr>
<tr>
<td>Isolation level</td>
<td>REPEATABLE READ</td>
</tr>
<tr>
<td>

`SQL Code`
</td>
<td>

```pgsql
BEGIN TRANSACTION;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

UPDATE Answer SET correct = TRUE WHERE id = $1;

UPDATE Answer SET correct = FALSE WHERE question_id = (SELECT question_id FROM Answer WHERE id = $1) AND id != $1;

END TRANSACTION;
```
</td>
</tr>
</table>

<table>
<tr>
<th>Transaction</th>
<th>TRAN13</th>
</tr>
<tr>
<td>Description</td>
<td>Edits the tags associated with a question.</td>
</tr>
<tr>
<td>Justification</td>
<td>As editing the tags involved deleting every tag associated with the question and inserting the new list, REPEATABLE READ is needed to ensure consistency.</td>
</tr>
<tr>
<td>Isolation level</td>
<td>REPEATABLE READ</td>
</tr>
<tr>
<td>

`SQL Code`
</td>
<td>

```pgsql
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

DELETE FROM PostTag WHERE post_id = (SELECT post_id FROM Question WHERE id = $1);

FOREACH tag_id IN ARRAY $2
LOOP
    INSERT INTO PostTag (post_id, tag_id) VALUES ((SELECT post_id FROM Question WHERE id = $1), tag_id);
END LOOP;

END TRANSACTION;
```
</td>
</tr>
</table>

<table>
<tr>
<th>Transaction</th>
<th>TRAN14</th>
</tr>
<tr>
<td>Description</td>
<td>Associates a user with a question to follow.</td>
</tr>
<tr>
<td>Justification</td>
<td>Due to needing to verify if an question exists, and in order to maintain consistency when saving the question to follow, REPEATABLE READ must be used.</td>
</tr>
<tr>
<td>Isolation level</td>
<td>REPEATABLE READ</td>
</tr>
<tr>
<td>

`SQL Code`
</td>
<td>

```pgsql
BEGIN TRANSACTION; SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

IF EXISTS (SELECT 1 FROM Question WHERE id = $1) THEN
   INSERT INTO FollowQuestion (user_id, question_id) 
   VALUES ($2, $1)
   ON CONFLICT (user_id, question_id) DO NOTHING; 
END IF;

END TRANSACTION;
```
</td>
</tr>
</table>

<table>
<tr>
<th>Transaction</th>
<th>TRAN15</th>
</tr>
<tr>
<td>Description</td>
<td>Associates a user with a tag to follow.</td>
</tr>
<tr>
<td>Justification</td>
<td>Due to needing to verify if an tag exists, and in order to maintain consistency when saving the tag to follow, REPEATABLE READ must be used.</td>
</tr>
<tr>
<td>Isolation level</td>
<td>REPEATABLE READ</td>
</tr>
<tr>
<td>

`SQL Code`
</td>
<td>

```pgsql
BEGIN TRANSACTION;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

IF EXISTS (SELECT 1 FROM Tag WHERE id = $1) THEN
    INSERT INTO FollowTag (user_id, tag_id)
    VALUES ($2, $1)
    ON CONFLICT (user_id, tag_id) DO NOTHING;
END IF;

END TRANSACTION;
```
</td>
</tr>
</table>

## Annex A. SQL Code

### A.1. Database schema

```pgsql
--------------------
-- Clean Database --
--------------------

DROP INDEX IF EXISTS user_post;
DROP INDEX IF EXISTS answer_question;

DROP INDEX IF EXISTS title_search;
DROP TRIGGER IF EXISTS questions_search_update ON Question;
DROP FUNCTION IF EXISTS questions_search_update;

ALTER TABLE IF EXISTS Question
DROP COLUMN IF EXISTS tsvectors;

DROP INDEX IF EXISTS name_search;
DROP TRIGGER IF EXISTS users_search_update ON Users;
DROP FUNCTION IF EXISTS users_search_update;

ALTER TABLE IF EXISTS Users
DROP COLUMN IF EXISTS tsvectors;

DROP TRIGGER IF EXISTS trigger_update_post_votes ON Vote;
DROP FUNCTION IF EXISTS update_post_votes;

DROP TRIGGER IF EXISTS trigger_update_medals_posts_upvoted ON Vote;
DROP FUNCTION IF EXISTS update_medals_posts_upvoted;

DROP TRIGGER IF EXISTS trigger_update_medals_posts_created ON Post;
DROP FUNCTION IF EXISTS update_medals_posts_created;

DROP TRIGGER IF EXISTS trigger_update_medals_questions_created ON Question;
DROP FUNCTION IF EXISTS update_medals_questions_created;

DROP TRIGGER IF EXISTS trigger_update_medals_answers_posted ON Answer;
DROP FUNCTION IF EXISTS update_medals_answers_posted;

DROP TABLE IF EXISTS Medals;
DROP TABLE IF EXISTS Vote;
DROP TABLE IF EXISTS Edition;
DROP TABLE IF EXISTS NotificationPost;
DROP TABLE IF EXISTS NotificationUser;
DROP TABLE IF EXISTS Notification;
DROP TABLE IF EXISTS FollowQuestion;
DROP TABLE IF EXISTS FollowTag;
DROP TABLE IF EXISTS PostTag;
DROP TABLE IF EXISTS Tag;
DROP TABLE IF EXISTS Report;
DROP TABLE IF EXISTS Comment;
DROP TABLE IF EXISTS Answer;
DROP TABLE IF EXISTS Question;
DROP TABLE IF EXISTS Post;
DROP TABLE IF EXISTS Users;

DROP TYPE IF EXISTS Permission;
DROP TYPE IF EXISTS NotificationType;

-----------
-- Types --
-----------

CREATE TYPE Permission 
AS ENUM('BLOCKED', 'REGULAR', 'MODERATOR', 'ADMIN');

CREATE TYPE NotificationType
AS ENUM('RESPONSE', 'REPORT', 'FOLLOW', 'MENTION', 'OTHER');

------------
-- Tables --
------------

CREATE TABLE Users(
    id SERIAL PRIMARY KEY,
    username TEXT UNIQUE NOT NULL,
    email TEXT UNIQUE NOT NULL,
    name TEXT NOT NULL,
    hashed_pw TEXT NOT NULL,
    profile_pic TEXT,
    bio TEXT,
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    role PERMISSION NOT NULL DEFAULT 'REGULAR'
);

CREATE TABLE Post(
    id SERIAL PRIMARY KEY,
    text TEXT NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    votes INTEGER DEFAULT 0,
    user_id INTEGER,
    FOREIGN KEY (user_id) REFERENCES Users(id) ON UPDATE CASCADE ON DELETE SET NULL
);

CREATE TABLE Question(
    id INTEGER PRIMARY KEY,
    title TEXT NOT NULL,
    FOREIGN KEY (id) REFERENCES Post(id) ON UPDATE CASCADE ON DELETE CASCADE
);

CREATE TABLE Answer(
    id INTEGER PRIMARY KEY, 
    question_id INT NOT NULL,
    correct BOOLEAN DEFAULT FALSE,
    FOREIGN KEY (id) REFERENCES Post(id) ON UPDATE CASCADE ON DELETE CASCADE,
    FOREIGN KEY (question_id) REFERENCES Question(id) ON UPDATE CASCADE ON DELETE CASCADE
);

CREATE TABLE Comment(
    id INTEGER PRIMARY KEY,
    post_id INTEGER NOT NULL,
    FOREIGN KEY (id) REFERENCES Post(id) ON UPDATE CASCADE ON DELETE CASCADE,
    FOREIGN KEY (post_id) REFERENCES Post(id) ON UPDATE CASCADE ON DELETE CASCADE
);

CREATE TABLE Vote(
    user_id INTEGER NOT NULL,
    post_id INTEGER NOT NULL,
    positive BOOLEAN,
    PRIMARY KEY (user_id, post_id),
    FOREIGN KEY (user_id) REFERENCES Users(id) ON UPDATE CASCADE ON DELETE SET NULL,
    FOREIGN KEY (post_id) REFERENCES Post(id) ON UPDATE CASCADE ON DELETE CASCADE
);

CREATE TABLE Medals(
    user_id INTEGER PRIMARY KEY,
    posts_upvoted BIGINT DEFAULT 0 CHECK (posts_upvoted >= 0),
    posts_created BIGINT DEFAULT 0 CHECK (posts_created >= 0),
    questions_created BIGINT DEFAULT 0 CHECK (questions_created >= 0),
    answers_posted BIGINT DEFAULT 0 CHECK (answers_posted >= 0),
    FOREIGN KEY (user_id) REFERENCES Users(id) ON UPDATE CASCADE ON DELETE CASCADE
);

CREATE TABLE Report(
    id SERIAL PRIMARY KEY,
    reason TEXT NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    user_id INTEGER NOT NULL,
    post_id INTEGER NOT NULL,
    FOREIGN KEY (user_id) REFERENCES Users(id) ON UPDATE CASCADE ON DELETE CASCADE,
    FOREIGN KEY (post_id) REFERENCES Post(id) ON UPDATE CASCADE ON DELETE SET NULL
);

CREATE TABLE Tag(
    id SERIAL PRIMARY KEY,
    name TEXT NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE TABLE PostTag(
    post_id INTEGER NOT NULL, 
    tag_id INTEGER NOT NULL,
    PRIMARY KEY (post_id, tag_id),
    FOREIGN KEY (post_id) REFERENCES Post(id) ON UPDATE CASCADE ON DELETE CASCADE,
    FOREIGN KEY (tag_id) REFERENCES Tag(id) ON UPDATE CASCADE ON DELETE CASCADE
);

CREATE TABLE FollowTag(
    user_id INTEGER NOT NULL, 
    tag_id INTEGER NOT NULL,
    PRIMARY KEY (user_id, tag_id),
    FOREIGN KEY (user_id) REFERENCES Users(id) ON UPDATE CASCADE ON DELETE CASCADE,
    FOREIGN KEY (tag_id) REFERENCES Tag(id) ON UPDATE CASCADE ON DELETE CASCADE
);

CREATE TABLE FollowQuestion(
    user_id INTEGER NOT NULL,
    question_id INTEGER NOT NULL,
    PRIMARY KEY (user_id, question_id),
    FOREIGN KEY (user_id) REFERENCES Users(id) ON UPDATE CASCADE ON DELETE CASCADE,
    FOREIGN KEY (question_id) REFERENCES Question(id) ON UPDATE CASCADE ON DELETE CASCADE
);

CREATE TABLE Notification(
    id SERIAL PRIMARY KEY,
    receiver INTEGER NOT NULL,
    description TEXT,
    type NotificationType NOT NULL DEFAULT 'OTHER',
    sent_at TIMESTAMP NOT NULL DEFAULT NOW(),
    FOREIGN KEY (receiver) REFERENCES Users(id) ON UPDATE CASCADE ON DELETE CASCADE
);

CREATE TABLE NotificationPost(
    notification_id INTEGER NOT NULL,
    post_id INTEGER NOT NULL,
    PRIMARY KEY (notification_id, post_id),
    FOREIGN KEY (notification_id) REFERENCES Post(id) ON UPDATE CASCADE ON DELETE CASCADE,
    FOREIGN KEY (post_id) REFERENCES Notification(id) ON UPDATE CASCADE ON DELETE CASCADE
);

CREATE TABLE NotificationUser(
    notification_id INTEGER NOT NULL,
    user_id INTEGER NOT NULL,
    PRIMARY KEY (notification_id, user_id),
    FOREIGN KEY (notification_id) REFERENCES Notification(id) ON UPDATE CASCADE ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES Users(id) ON UPDATE CASCADE ON DELETE CASCADE
);

CREATE TABLE Edition(
    id SERIAL PRIMARY KEY,
    post_id INTEGER NOT NULL,
    old_title TEXT,
    new_title TEXT,
    old TEXT NOT NULL,
    new TEXT NOT NULL,
    made_at TIMESTAMP NOT NULL DEFAULT NOW(),
    FOREIGN KEY (post_id) REFERENCES Post(id) ON UPDATE CASCADE ON DELETE CASCADE
);

-------------
-- Indexes --
-------------

--                            --
-- Performance Search Indexes --
--                            --

CREATE INDEX user_post ON Post USING hash (user_id);

CREATE INDEX answer_question ON ANSWER USING hash (question_id);

--                          --
-- Full-text Search Indexes --
--                          --

-- Name Search --

-- Add column to Users to store computed ts_vector.
ALTER TABLE Users
ADD COLUMN tsvectors TSVECTOR;

-- Create a function to automatically update ts_vectors for Users.
CREATE FUNCTION users_search_update()
RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        NEW.tsvectors = setweight(to_tsvector('english', NEW.username), 'A');
    END IF;
    IF TG_OP = 'UPDATE' THEN
        IF (NEW.username <> OLD.username) THEN
            NEW.tsvectors = setweight(to_tsvector('english', NEW.username), 'A');
        END IF;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Create a trigger before insert or update on Users.
CREATE TRIGGER users_search_update
BEFORE INSERT OR UPDATE ON Users
FOR EACH ROW
EXECUTE PROCEDURE users_search_update();

-- Create a GIN index for ts_vectors in Users.
CREATE INDEX name_search ON Users USING GIN (tsvectors);

--
-- Question search --
--

-- Add column to Question to store computed ts_vector.
ALTER TABLE Question
ADD COLUMN tsvectors TSVECTOR;

-- Create a function to automatically update ts_vectors for Questions.
CREATE FUNCTION questions_search_update()
RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        NEW.tsvectors = setweight(to_tsvector('english', NEW.title), 'A');
    END IF;
    IF TG_OP = 'UPDATE' THEN
        IF (NEW.title <> OLD.title) THEN
            NEW.tsvectors = setweight(to_tsvector('english', NEW.title), 'A');
        END IF;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Create a trigger before insert or update on Question.
CREATE TRIGGER questions_search_update
BEFORE INSERT OR UPDATE ON Question
FOR EACH ROW
EXECUTE PROCEDURE questions_search_update();

CREATE INDEX title_search ON Question USING GIN (tsvectors);

-----------------------
-- Triggers and UDFs --
-----------------------

--Post(votes)
CREATE OR REPLACE FUNCTION update_post_votes()
RETURNS TRIGGER AS $$
BEGIN
    UPDATE Post
    SET votes = (SELECT COUNT(*) FROM Vote WHERE post_id = NEW.post_id AND positive = TRUE) -
                (SELECT COUNT(*) FROM Vote WHERE post_id = NEW.post_id AND positive = FALSE)
    WHERE id = NEW.post_id;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_update_post_votes
AFTER INSERT OR UPDATE ON Vote
FOR EACH ROW
EXECUTE FUNCTION update_post_votes();

--Medals(posts_upvoted)
CREATE OR REPLACE FUNCTION update_medals_posts_upvoted()
RETURNS TRIGGER AS $$
BEGIN
    UPDATE Medals
    SET posts_upvoted = (SELECT COUNT(*) FROM Vote WHERE user_id = NEW.user_id AND positive = TRUE)
    WHERE user_id = NEW.user_id;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_update_medals_posts_upvoted
AFTER INSERT OR UPDATE ON Vote
FOR EACH ROW
EXECUTE FUNCTION update_medals_posts_upvoted();

-- Medals(posts_created)
CREATE OR REPLACE FUNCTION update_medals_posts_created()
RETURNS TRIGGER AS $$
BEGIN
    UPDATE Medals
    SET posts_created = (SELECT COUNT(*) FROM Post WHERE user_id = NEW.user_id)
    WHERE user_id = NEW.user_id;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_update_medals_posts_created
AFTER INSERT ON Post
FOR EACH ROW
EXECUTE FUNCTION update_medals_posts_created();

-- Medals(questions_created)
CREATE OR REPLACE FUNCTION update_medals_questions_created()
RETURNS TRIGGER AS $$
DECLARE
	user_id2 INTEGER;
BEGIN
	SELECT user_id INTO user_id2
	FROM Post
	WHERE id = NEW.id;

    UPDATE Medals
    SET questions_created = (SELECT COUNT(*) FROM Question WHERE id IN (SELECT id FROM Post WHERE user_id = user_id2))
    WHERE user_id = user_id2;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_update_medals_questions_created
AFTER INSERT ON Question
FOR EACH ROW
EXECUTE FUNCTION update_medals_questions_created();

-- Medals(answers_posted)
CREATE OR REPLACE FUNCTION update_medals_answers_posted()
RETURNS TRIGGER AS $$
DECLARE
	user_id2 INTEGER;
BEGIN
	SELECT user_id INTO user_id2
	FROM Post
	WHERE id = NEW.id;

    UPDATE Medals
    SET answers_posted = (SELECT COUNT(*) FROM Answer WHERE id IN (SELECT id FROM Post WHERE user_id = user_id2))
    WHERE user_id = user_id2;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_update_medals_answers_posted
AFTER INSERT ON Answer
FOR EACH ROW
EXECUTE FUNCTION update_medals_answers_posted();
```

Also available inside the repository [here](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24125/-/blob/main/db/schema.sql).

### A.2. Database population

```pgsql
-- populate users
insert into Users (id, username, email, name, hashed_pw, bio) values (1, 'rribey0', 'rribey0@nba.com', 'Royall Ribey', '$2a$04$m3oUT3XSxH93USGiSEogYexD3SIIM5fIMHJY//pfh4BReYzjJ1s4O', 'Integer non velit. Donec diam neque, vestibulum eget, vulputate ut, ultrices vel, augue. Vestibulum ante ipsum primis in faucibus orci luctus et ultrices posuere cubilia Curae; Donec pharetra, magna vestibulum aliquet ultrices, erat tortor sollicitudin mi, sit amet lobortis sapien sapien non mi. Integer ac neque. Duis bibendum. Morbi non quam nec dui luctus rutrum. Nulla tellus. In sagittis dui vel nisl. Duis ac nibh.');
insert into Users (id, username, email, name, hashed_pw, bio) values (2, 'otortice1', 'otortice1@skype.com', 'Orelle Tortice', '$2a$04$LyeQ15rIX9lc.atBu.orU.4iIXUqcxw6asCj7TIxXFLs54ee3k.Bu', 'Pellentesque eget nunc. Donec quis orci eget orci vehicula condimentum. Curabitur in libero ut massa volutpat convallis. Morbi odio odio, elementum eu, interdum eu, tincidunt in, leo.');
insert into Users (id, username, email, name, hashed_pw, bio) values (3, 'jhele2', 'jhele2@rediff.com', 'Jasun Hele', '$2a$04$MjZjnzA0KqzazYYVEJjFu.H06YCCoWEoVDUaFU/9XJxQP8DgFubAG', 'Vestibulum ante ipsum primis in faucibus orci luctus et ultrices posuere cubilia Curae; Mauris viverra diam vitae quam. Suspendisse potenti. Nullam porttitor lacus at turpis. Donec posuere metus vitae ipsum. Aliquam non mauris. Morbi non lectus. Aliquam sit amet diam in magna bibendum imperdiet. Nullam orci pede, venenatis non, sodales sed, tincidunt eu, felis. Fusce posuere felis sed lacus. Morbi sem mauris, laoreet ut, rhoncus aliquet, pulvinar sed, nisl. Nunc rhoncus dui vel sem. Sed sagittis. Nam congue, risus semper porta volutpat, quam pede lobortis ligula, sit amet eleifend pede libero quis orci.');
insert into Users (id, username, email, name, hashed_pw, bio) values (4, 'gprettjohn3', 'gprettjohn3@fotki.com', 'Gabriella Prettjohn', '$2a$04$C69SztVonFdMT1jQXfCLzeXu5C2Jjz9W2i3eSHrhz5AlHMskUBZV.', 'Phasellus id sapien in sapien iaculis congue. Vivamus metus arcu, adipiscing molestie, hendrerit at, vulputate vitae, nisl. Aenean lectus. Pellentesque eget nunc. Donec quis orci eget orci vehicula condimentum. Curabitur in libero ut massa volutpat convallis. Morbi odio odio, elementum eu, interdum eu, tincidunt in, leo. Maecenas pulvinar lobortis est. Phasellus sit amet erat. Nulla tempus. Vivamus in felis eu sapien cursus vestibulum. Proin eu mi.');
insert into Users (id, username, email, name, hashed_pw, bio) values (5, 'hflancinbaum4', 'hflancinbaum4@sfgate.com', 'Heywood Flancinbaum', '$2a$04$vH35.yOf9rYt4X6I2r9VfuOMHP1tpLBPYOLDj4uuLZWBo1la0hR/e', 'Integer pede justo, lacinia eget, tincidunt eget, tempus vel, pede. Morbi porttitor lorem id ligula. Suspendisse ornare consequat lectus. In est risus, auctor sed, tristique in, tempus sit amet, sem. Fusce consequat.');
insert into Users (id, username, email, name, hashed_pw, bio) values (6, 'fgebb5', 'fgebb5@jugem.jp', 'Falkner Gebb', '$2a$04$iP77P2ijrZzZJJosBZV83OPR/jZV7QLhqqDXER7CjcOmryM5d8BVa', 'Nullam sit amet turpis elementum ligula vehicula consequat. Morbi a ipsum. Integer a nibh. In quis justo. Maecenas rhoncus aliquam lacus.');
insert into Users (id, username, email, name, hashed_pw, bio) values (7, 'arawlence6', 'arawlence6@skyrock.com', 'Anselma Rawlence', '$2a$04$c3VoCp0/.Fj0g8hC8Ni7bedhZha6NNHLEmKpvMHi8iG6iCicurOD2', 'Nunc rhoncus dui vel sem. Sed sagittis. Nam congue, risus semper porta volutpat, quam pede lobortis ligula, sit amet eleifend pede libero quis orci. Nullam molestie nibh in lectus. Pellentesque at nulla. Suspendisse potenti. Cras in purus eu magna vulputate luctus. Cum sociis natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus. Vivamus vestibulum sagittis sapien. Cum sociis natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus. Etiam vel augue. Vestibulum rutrum rutrum neque. Aenean auctor gravida sem. Praesent id massa id nisl venenatis lacinia. Aenean sit amet justo. Morbi ut odio. Cras mi pede, malesuada in, imperdiet et, commodo vulputate, justo.');
insert into Users (id, username, email, name, hashed_pw, bio) values (8, 'adurie7', 'adurie7@godaddy.com', 'Ayn Durie', '$2a$04$mOd5/u6ldZNiDGG7HKJ3M.kB2FwDU5nKjE22pBApKLtrhto8NYzo.', 'Cras mi pede, malesuada in, imperdiet et, commodo vulputate, justo. In blandit ultrices enim. Lorem ipsum dolor sit amet, consectetuer adipiscing elit. Proin interdum mauris non ligula pellentesque ultrices. Phasellus id sapien in sapien iaculis congue. Vivamus metus arcu, adipiscing molestie, hendrerit at, vulputate vitae, nisl. Aenean lectus.');
insert into Users (id, username, email, name, hashed_pw, bio) values (9, 'kfiddler8', 'kfiddler8@merriam-webster.com', 'Killy Fiddler', '$2a$04$h9b9sZgSAjZ6OddIiRtY6O.dpl1.1WBeagFEDgx3Bgw2BnB3o31cC', 'Vestibulum quam sapien, varius ut, blandit non, interdum in, ante. Vestibulum ante ipsum primis in faucibus orci luctus et ultrices posuere cubilia Curae; Duis faucibus accumsan odio. Curabitur convallis. Duis consequat dui nec nisi volutpat eleifend. Donec ut dolor. Morbi vel lectus in quam fringilla rhoncus. Mauris enim leo, rhoncus sed, vestibulum sit amet, cursus id, turpis. Integer aliquet, massa id lobortis convallis, tortor risus dapibus augue, vel accumsan tellus nisi eu orci. Mauris lacinia sapien quis libero. Nullam sit amet turpis elementum ligula vehicula consequat. Morbi a ipsum. Integer a nibh. In quis justo. Maecenas rhoncus aliquam lacus. Morbi quis tortor id nulla ultrices aliquet. Maecenas leo odio, condimentum id, luctus nec, molestie sed, justo.');
insert into Users (id, username, email, name, hashed_pw, bio) values (10, 'gronan9', 'gronan9@geocities.com', 'Guinna Ronan', '$2a$04$My947ao2yzf3j5nbXjDiGuiRM8P/m0hjZM2tDtwLl6TVo4.FMU7jy', 'Aliquam quis turpis eget elit sodales scelerisque. Mauris sit amet eros. Suspendisse accumsan tortor quis turpis. Sed ante. Vivamus tortor. Duis mattis egestas metus. Aenean fermentum. Donec ut mauris eget massa tempor convallis. Nulla neque libero, convallis eget, eleifend luctus, ultricies eu, nibh. Quisque id justo sit amet sapien dignissim vestibulum. Vestibulum ante ipsum primis in faucibus orci luctus et ultrices posuere cubilia Curae; Nulla dapibus dolor vel est.');
insert into Users (id, username, email, name, hashed_pw, bio) values (11, 'hfairleigha', 'hfairleigha@nifty.com', 'Henrik Fairleigh', '$2a$04$Q1aveDU1.Crqzp6JZp7Peu9btQY2rZXTHXP.hr3uRtD01TbC9Li5m', 'Suspendisse accumsan tortor quis turpis. Sed ante. Vivamus tortor. Duis mattis egestas metus. Aenean fermentum. Donec ut mauris eget massa tempor convallis. Nulla neque libero, convallis eget, eleifend luctus, ultricies eu, nibh. Quisque id justo sit amet sapien dignissim vestibulum. Vestibulum ante ipsum primis in faucibus orci luctus et ultrices posuere cubilia Curae; Nulla dapibus dolor vel est. Donec odio justo, sollicitudin ut, suscipit a, feugiat et, eros. Vestibulum ac est lacinia nisi venenatis tristique. Fusce congue, diam id ornare imperdiet, sapien urna pretium nisl, ut volutpat sapien arcu sed augue. Aliquam erat volutpat. In congue. Etiam justo.');
insert into Users (id, username, email, name, hashed_pw, bio) values (12, 'ncristeab', 'ncristeab@blogspot.com', 'Norman Cristea', '$2a$04$Zry.j8R8jEaRKdgb5EX1HesyDBuEMlwUBc/J4EfAGpZGJXFmsAhiq', 'Ut tellus. Nulla ut erat id mauris vulputate elementum. Nullam varius. Nulla facilisi. Cras non velit nec nisi vulputate nonummy. Maecenas tincidunt lacus at velit. Vivamus vel nulla eget eros elementum pellentesque. Quisque porta volutpat erat.');
```

Also available in full inside the repository [here](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24125/-/blob/main/db/populate.sql).

---

## Revision history

Changes made to the first submission:

- Mandatory [technical requirements (TR01-TR04)](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24125/-/wikis/er#32-technical-requirements) were not highlighted as such, due to converting between Docx and Markdown. They are now.
- Added Badges to Clarifier user stories. (There was a mention of badges in the Business Rules, but no user stories related to them)

GROUP24125, 04/11/2024

* Gabriel Lima, up202206693@up.pt (Editor)
* Sara Cortez, up202205636@up.pt
* Beatriz Ferreira, up202205612@up.pt