# -CRUD-workflow
CREATE DATABASE student_feedback_app;

USE student_feedback_app;

CREATE TABLE feedback (
    feedback_id INT AUTO_INCREMENT PRIMARY KEY,
    student_name VARCHAR(100) NOT NULL,
    course_name VARCHAR(100) NOT NULL,
    rating INT CHECK (rating BETWEEN 1 AND 5),
    comments TEXT,
    submitted_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);


INSERT INTO feedback (student_name, course_name, rating, comments)
VALUES
('Amit Kumar', 'Data Analytics Basics', 5, 'Very informative and practical.'),
('Priya Sharma', 'Advanced Python', 4, 'Good course but needs more examples.'),
('Ravi Patel', 'Leadership Skills', 3, 'Decent, but could be more interactive.');


-- View all feedback
SELECT * FROM feedback;

-- View feedback for a specific course
SELECT student_name, rating, comments
FROM feedback
WHERE course_name = 'Advanced Python';

-- Average rating per course
SELECT course_name, AVG(rating) AS avg_rating
FROM feedback
GROUP BY course_name;


-- Update Ravi’s feedback
UPDATE feedback
SET rating = 4, comments = 'Much better after second session.'
WHERE feedback_id = 3;



-- Delete Priya’s feedback
DELETE FROM feedback
WHERE feedback_id = 2;


SELECT student_name, comments,
       CASE
           WHEN rating >= 4 THEN 'Positive'
           WHEN rating = 3 THEN 'Neutral'
           ELSE 'Negative'
       END AS sentiment
FROM feedback;


SELECT course_name
FROM feedback
GROUP BY course_name
HAVING AVG(rating) >= 4;
