SELECT * FROM netflix;

SELECT show_id, type FROM netflix;

SELECT show_id, release_year FROM netflix;

SELECT show_id, country FROM netflix;

SELECT show_id, rating FROM netflix;

SELECT type, country FROM netflix;

SELECT type, rating FROM netflix;

SELECT type, release_year FROM netflix;

SELECT country, rating FROM netflix;

SELECT country, release_year FROM netflix;

SELECT director, country FROM netflix;

SELECT director, rating FROM netflix;

SELECT cast, country FROM netflix;

SELECT cast, rating FROM netflix;

SELECT listed_in, rating FROM netflix;

SELECT listed_in, country FROM netflix;

SELECT duration, rating FROM netflix;

SELECT duration, type FROM netflix;

SELECT date_added, country FROM netflix;

SELECT date_added, type FROM netflix;

SELECT type FROM netflix WHERE release_year>2015;

SELECT country FROM netflix WHERE release_year<2000;

SELECT rating FROM netflix WHERE type='Movie';

SELECT rating FROM netflix WHERE type='TV Show';

SELECT director FROM netflix WHERE country='India';

SELECT director FROM netflix WHERE country='United States';

SELECT cast FROM netflix WHERE rating='TV-MA';

SELECT cast FROM netflix WHERE rating='PG';

SELECT listed_in FROM netflix WHERE release_year>2018;

SELECT listed_in FROM netflix WHERE release_year BETWEEN 2010 AND 2020;

SELECT duration FROM netflix WHERE type='Movie';

SELECT duration FROM netflix WHERE type='TV Show';

SELECT date_added FROM netflix WHERE country='Canada';

SELECT date_added FROM netflix WHERE country='Japan';

SELECT release_year FROM netflix ORDER BY release_year DESC;

SELECT release_year FROM netflix ORDER BY release_year ASC;

SELECT country FROM netflix ORDER BY country;

SELECT rating FROM netflix ORDER BY rating;

SELECT director FROM netflix ORDER BY director;

SELECT duration FROM netflix ORDER BY duration;

SELECT type FROM netflix LIMIT 5;

SELECT country FROM netflix LIMIT 10;

SELECT rating FROM netflix LIMIT 15;

SELECT director FROM netflix LIMIT 20;

SELECT cast FROM netflix LIMIT 25;

SELECT listed_in FROM netflix LIMIT 30;

SELECT duration FROM netflix LIMIT 12;

SELECT date_added FROM netflix LIMIT 18;

SELECT release_year FROM netflix LIMIT 22;

SELECT COUNT(*) FROM netflix;

SELECT COUNT(*) FROM netflix WHERE type='Movie';

SELECT COUNT(*) FROM netflix WHERE type='TV Show';

SELECT COUNT(DISTINCT country) FROM netflix;

SELECT COUNT(DISTINCT rating) FROM netflix;

SELECT COUNT(DISTINCT release_year) FROM netflix;

SELECT DISTINCT type FROM netflix;

SELECT DISTINCT country FROM netflix;

SELECT DISTINCT rating FROM netflix;

SELECT DISTINCT release_year FROM netflix;

SELECT country FROM netflix WHERE country IN ('India','Japan');

SELECT country FROM netflix WHERE country IN ('Canada','France');

SELECT rating FROM netflix WHERE rating IN ('PG','R');

SELECT rating FROM netflix WHERE rating IN ('TV-G','TV-Y');

SELECT rating FROM netflix WHERE rating NOT IN ('TV-MA');

SELECT release_year FROM netflix WHERE release_year IN (2018,2019,2020);

SELECT release_year FROM netflix WHERE release_year>=2015;

SELECT release_year FROM netflix WHERE release_year<=2005;

SELECT country FROM netflix WHERE release_year=2019;

SELECT country FROM netflix WHERE release_year=2020;

SELECT rating FROM netflix WHERE release_year=2018;

SELECT rating FROM netflix WHERE release_year=2017;

SELECT rating FROM netflix WHERE release_year=2016;

SELECT rating FROM netflix WHERE release_year=2015;

SELECT rating FROM netflix WHERE release_year=2014;

SELECT rating FROM netflix WHERE release_year=2013;

SELECT rating FROM netflix WHERE release_year=2012;

SELECT rating FROM netflix WHERE release_year=2011;

SELECT rating FROM netflix WHERE release_year=2010;

SELECT director FROM netflix WHERE director IS NULL;

SELECT director FROM netflix WHERE director IS NOT NULL;

SELECT cast FROM netflix WHERE cast IS NULL;

SELECT cast FROM netflix WHERE cast IS NOT NULL;

SELECT country FROM netflix WHERE country IS NULL;

SELECT country FROM netflix WHERE country IS NOT NULL;

SELECT listed_in FROM netflix ORDER BY listed_in;

SELECT listed_in FROM netflix ORDER BY listed_in DESC;

SELECT duration FROM netflix ORDER BY duration DESC;

SELECT duration FROM netflix ORDER BY duration ASC;

SELECT director FROM netflix ORDER BY director DESC;

SELECT country FROM netflix ORDER BY country DESC;

SELECT rating FROM netflix ORDER BY rating DESC;

SELECT release_year FROM netflix ORDER BY release_year DESC LIMIT 10;

SELECT release_year FROM netflix ORDER BY release_year ASC LIMIT 10;

SELECT duration FROM netflix WHERE duration='90 min';

SELECT duration FROM netflix WHERE duration='100 min';

SELECT duration FROM netflix WHERE duration='1 Season';

SELECT duration FROM netflix WHERE duration='2 Seasons';

SELECT show_id FROM netflix;

SELECT show_id, director FROM netflix;

SELECT show_id, cast FROM netflix;

SELECT show_id, listed_in FROM netflix;

SELECT show_id, duration FROM netflix;

SELECT type, duration FROM netflix WHERE type='Movie';

SELECT type, duration FROM netflix WHERE type='TV Show';

SELECT country, duration FROM netflix WHERE country='India';

SELECT country, duration FROM netflix WHERE country='United States';

SELECT country, rating FROM netflix WHERE rating='TV-14';

SELECT country, rating FROM netflix WHERE rating='TV-PG';

SELECT release_year, rating FROM netflix WHERE rating='PG';

SELECT release_year, rating FROM netflix WHERE rating='R';

SELECT director, release_year FROM netflix WHERE release_year>2010;

SELECT director, release_year FROM netflix WHERE release_year<2005;

SELECT cast, release_year FROM netflix WHERE release_year BETWEEN 2000 AND 2010;

SELECT cast, release_year FROM netflix WHERE release_year BETWEEN 2011 AND 2020;

SELECT listed_in, release_year FROM netflix WHERE release_year>2018;

SELECT listed_in, release_year FROM netflix WHERE release_year<2015;

SELECT duration, release_year FROM netflix WHERE release_year=2019;

SELECT duration, release_year FROM netflix WHERE release_year=2020;

SELECT duration, release_year FROM netflix WHERE release_year=2021;

SELECT date_added, rating FROM netflix WHERE rating='TV-MA';

SELECT date_added, rating FROM netflix WHERE rating='PG-13';

SELECT date_added, type FROM netflix WHERE type='Movie';

SELECT date_added, type FROM netflix WHERE type='TV Show';

SELECT show_id, country FROM netflix ORDER BY show_id;

SELECT show_id, country FROM netflix ORDER BY show_id DESC;

SELECT director, country FROM netflix ORDER BY country;

SELECT director, country FROM netflix ORDER BY director;

SELECT cast, country FROM netflix ORDER BY cast;

SELECT cast, country FROM netflix ORDER BY country DESC;

SELECT listed_in, rating FROM netflix ORDER BY rating;

SELECT listed_in, rating FROM netflix ORDER BY listed_in DESC;

SELECT duration, rating FROM netflix ORDER BY duration;

SELECT duration, rating FROM netflix ORDER BY duration DESC;

SELECT date_added, country FROM netflix ORDER BY date_added;

SELECT date_added, country FROM netflix ORDER BY date_added DESC;

SELECT release_year, type FROM netflix ORDER BY release_year;

SELECT release_year, type FROM netflix ORDER BY release_year DESC;

SELECT COUNT(show_id) FROM netflix;

SELECT COUNT(country) FROM netflix;

SELECT COUNT(director) FROM netflix;

SELECT COUNT(cast) FROM netflix;

SELECT COUNT(listed_in) FROM netflix;

SELECT COUNT(duration) FROM netflix;

SELECT COUNT(date_added) FROM netflix;

SELECT DISTINCT duration FROM netflix;

SELECT DISTINCT listed_in FROM netflix;

SELECT DISTINCT director FROM netflix;

SELECT DISTINCT cast FROM netflix;

SELECT DISTINCT date_added FROM netflix;

SELECT DISTINCT release_year FROM netflix;

SELECT DISTINCT rating FROM netflix;

SELECT type FROM netflix WHERE release_year>2017;

SELECT type FROM netflix WHERE release_year<2000;

SELECT country FROM netflix WHERE rating='TV-G';

SELECT country FROM netflix WHERE rating='TV-Y';

SELECT rating FROM netflix WHERE country='India';

SELECT rating FROM netflix WHERE country='Canada';

SELECT rating FROM netflix WHERE country='France';

SELECT director FROM netflix WHERE rating='TV-14';

SELECT director FROM netflix WHERE rating='PG';

SELECT director FROM netflix WHERE rating='R';

SELECT cast FROM netflix WHERE rating='TV-MA';

SELECT cast FROM netflix WHERE rating='TV-PG';

SELECT listed_in FROM netflix WHERE rating='PG-13';

SELECT listed_in FROM netflix WHERE rating='TV-Y7';

SELECT duration FROM netflix WHERE rating='TV-G';

SELECT duration FROM netflix WHERE rating='TV-Y';

SELECT date_added FROM netflix WHERE rating='R';

SELECT date_added FROM netflix WHERE rating='PG';

SELECT release_year FROM netflix WHERE rating='TV-MA';

SELECT release_year FROM netflix WHERE rating='PG-13';

SELECT country FROM netflix LIMIT 3;

SELECT rating FROM netflix LIMIT 7;

SELECT director FROM netflix LIMIT 11;

SELECT cast FROM netflix LIMIT 13;

SELECT listed_in FROM netflix LIMIT 17;

SELECT duration FROM netflix LIMIT 19;

SELECT date_added FROM netflix LIMIT 21;

SELECT release_year FROM netflix LIMIT 23;

SELECT show_id FROM netflix LIMIT 9;

SELECT type FROM netflix LIMIT 14;

SELECT country FROM netflix WHERE country IS NOT NULL;

SELECT director FROM netflix WHERE director IS NOT NULL;

SELECT cast FROM netflix WHERE cast IS NOT NULL;

SELECT listed_in FROM netflix WHERE listed_in IS NOT NULL;

SELECT duration FROM netflix WHERE duration IS NOT NULL;

SELECT date_added FROM netflix WHERE date_added IS NOT NULL;

SELECT rating FROM netflix WHERE rating IS NOT NULL;

SELECT release_year FROM netflix WHERE release_year IS NOT NULL;

SELECT show_id FROM netflix WHERE show_id IS NOT NULL;

SELECT type FROM netflix WHERE type IS NOT NULL;

SELECT country, rating FROM netflix;

SELECT release_year FROM netflix WHERE release_year > 2010;

SELECT director FROM netflix LIMIT 15;

SELECT type FROM netflix WHERE type='Movie';

SELECT duration FROM netflix ORDER BY duration DESC;

SELECT country FROM netflix WHERE country='India';

SELECT rating FROM netflix ORDER BY rating;

SELECT listed_in FROM netflix LIMIT 10;

SELECT COUNT(*) FROM netflix;

SELECT DISTINCT country FROM netflix;

SELECT release_year, rating FROM netflix;

SELECT director, country FROM netflix ORDER BY country;

SELECT duration FROM netflix WHERE type='TV Show';


SELECT release_year FROM netflix LIMIT 20;

SELECT country FROM netflix WHERE release_year=2019;

SELECT rating FROM netflix WHERE rating='PG';

SELECT listed_in FROM netflix ORDER BY listed_in;

SELECT cast FROM netflix LIMIT 25;

SELECT COUNT(DISTINCT country) FROM netflix;

SELECT duration FROM netflix LIMIT 12;



SELECT country FROM netflix ORDER BY country DESC;

SELECT release_year FROM netflix WHERE release_year < 2005;
SELECT rating FROM netflix LIMIT 7;

SELECT director FROM netflix WHERE rating='TV-14';

SELECT listed_in FROM netflix WHERE rating='PG-13';

SELECT duration FROM netflix WHERE rating='TV-MA';

SELECT release_year FROM netflix ORDER BY release_year DESC;

SELECT country FROM netflix LIMIT 5;

SELECT cast FROM netflix WHERE cast IS NOT NULL;

SELECT listed_in FROM netflix LIMIT 30;


SELECT rating FROM netflix WHERE country='Canada';

SELECT director FROM netflix ORDER BY director;

SELECT duration FROM netflix WHERE duration='90 min';

SELECT release_year FROM netflix WHERE release_year=2020;

SELECT country FROM netflix WHERE rating='TV-G';

SELECT COUNT(rating) FROM netflix;

SELECT type FROM netflix LIMIT 8;

SELECT listed_in FROM netflix WHERE country='India';
SELECT duration FROM netflix ORDER BY duration ASC;

SELECT director FROM netflix LIMIT 18;


SELECT rating FROM netflix WHERE release_year=2018;

SELECT country FROM netflix WHERE release_year=2017;

SELECT duration FROM netflix LIMIT 9;
SELECT listed_in FROM netflix WHERE rating='R';

SELECT COUNT(DISTINCT rating) FROM netflix;

SELECT release_year FROM netflix WHERE rating='TV-MA';
SELECT director FROM netflix WHERE director IS NOT NULL;

SELECT country FROM netflix WHERE country IS NOT NULL;

SELECT rating FROM netflix WHERE rating='TV-Y';

SELECT listed_in FROM netflix ORDER BY listed_in DESC;


SELECT duration FROM netflix WHERE type='Movie';

SELECT release_year FROM netflix LIMIT 14;

SELECT country FROM netflix WHERE country='Japan';
SELECT director FROM netflix WHERE rating='PG';

SELECT rating FROM netflix LIMIT 11;

SELECT listed_in FROM netflix WHERE release_year>2015;
SELECT duration FROM netflix ORDER BY duration DESC LIMIT 10;

SELECT country FROM netflix ORDER BY country LIMIT 10;
SELECT release_year FROM netflix WHERE release_year BETWEEN 2010 AND 2020;

SELECT COUNT(duration) FROM netflix;



SELECT director FROM netflix LIMIT 22;

SELECT country FROM netflix WHERE rating='TV-MA';

SELECT rating FROM netflix WHERE country='India';
SELECT listed_in FROM netflix LIMIT 16;

SELECT duration FROM netflix WHERE release_year=2019;

SELECT release_year FROM netflix WHERE release_year>=2018;

SELECT country FROM netflix ORDER BY country DESC LIMIT 10;

SELECT director FROM netflix WHERE country='United States';
SELECT rating FROM netflix WHERE rating IN ('PG','R');

SELECT listed_in FROM netflix WHERE rating='TV-PG';



SELECT duration FROM netflix LIMIT 13;
SELECT country FROM netflix WHERE country='France';

SELECT director FROM netflix WHERE release_year=2015;

SELECT release_year FROM netflix WHERE release_year=2016;
SELECT rating FROM netflix ORDER BY rating DESC;

SELECT listed_in FROM netflix WHERE release_year=2021;
SELECT COUNT(country) FROM netflix;

SELECT duration FROM netflix WHERE rating='PG-13';

SELECT country FROM netflix WHERE rating='TV-Y7';
SELECT director FROM netflix ORDER BY director DESC;


SELECT release_year FROM netflix LIMIT 6;

SELECT listed_in FROM netflix WHERE listed_in IS NOT NULL;

SELECT rating FROM netflix WHERE rating IS NOT NULL;

SELECT country FROM netflix WHERE release_year>2012;

SELECT duration FROM netflix LIMIT 19;

SELECT director FROM netflix WHERE release_year<2010;

SELECT listed_in FROM netflix LIMIT 17;

SELECT rating FROM netflix WHERE rating='TV-G';

SELECT country FROM netflix ORDER BY country ASC;

SELECT duration FROM netflix ORDER BY duration LIMIT 10;



SELECT director FROM netflix LIMIT 24;

SELECT rating FROM netflix WHERE country='United States';

SELECT listed_in FROM netflix WHERE country='Canada';

SELECT duration FROM netflix WHERE release_year=2017;
SELECT release_year FROM netflix ORDER BY release_year ASC LIMIT 10;

SELECT country FROM netflix WHERE country='Germany';


SELECT rating FROM netflix LIMIT 21;
SELECT listed_in FROM netflix WHERE rating='TV-Y';

SELECT duration FROM netflix WHERE rating='TV-G';

SELECT director FROM netflix WHERE rating='TV-Y7';



SELECT release_year FROM netflix WHERE release_year=2011;

SELECT country FROM netflix LIMIT 4;


SELECT listed_in FROM netflix ORDER BY listed_in ASC LIMIT 10;
SELECT rating FROM netflix WHERE release_year=2014;

SELECT director FROM netflix WHERE release_year=2012;

SELECT duration FROM netflix LIMIT 23;

SELECT country FROM netflix WHERE country='Australia';

SELECT rating FROM netflix WHERE rating='PG-13';

SELECT listed_in FROM netflix LIMIT 26;

SELECT COUNT(release_year) FROM netflix;



SELECT director FROM netflix LIMIT 28;

SELECT release_year FROM netflix WHERE release_year=2008;

SELECT duration FROM netflix WHERE rating='R';

SELECT country FROM netflix WHERE rating='PG';

SELECT listed_in FROM netflix WHERE rating='TV-14';

SELECT rating FROM netflix ORDER BY rating LIMIT 10;

SELECT country FROM netflix WHERE country='Brazil';

SELECT director FROM netflix WHERE rating='TV-MA';

SELECT release_year FROM netflix WHERE release_year=2006;

SELECT duration FROM netflix LIMIT 27;


SELECT listed_in FROM netflix WHERE country='Japan';

SELECT rating FROM netflix WHERE release_year=2009;

SELECT director FROM netflix LIMIT 29;

SELECT country FROM netflix ORDER BY country DESC LIMIT 15;

SELECT duration FROM netflix ORDER BY duration DESC LIMIT 15;

SELECT listed_in FROM netflix WHERE release_year=2013;

SELECT rating FROM netflix WHERE release_year=2012;
SELECT director FROM netflix WHERE release_year=2014;

SELECT country FROM netflix LIMIT 9;
SELECT COUNT(director) FROM netflix;



SELECT release_year FROM netflix WHERE release_year=2007;
SELECT listed_in FROM netflix WHERE rating='PG';

SELECT duration FROM netflix WHERE release_year=2016;
SELECT director FROM netflix WHERE rating='TV-G';

SELECT rating FROM netflix WHERE country='France';
SELECT country FROM netflix ORDER BY country LIMIT 12;

SELECT duration FROM netflix LIMIT 31;

SELECT listed_in FROM netflix LIMIT 33;

SELECT release_year FROM netflix WHERE release_year=2004;

SELECT COUNT(listed_in) FROM netflix;


