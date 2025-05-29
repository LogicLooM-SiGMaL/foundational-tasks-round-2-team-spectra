# Please write your answers for Task 2 here ...
-- Ships table
CREATE TABLE ships (
    ship_id INTEGER PRIMARY KEY AUTOINCREMENT,
    ship_name VARCHAR(100),
    ship_type VARCHAR(50)
);

-- Crew table
CREATE TABLE crew (
    crew_id INTEGER PRIMARY KEY AUTOINCREMENT,
    name VARCHAR(100),
    rank VARCHAR(50),
    ship_id INTEGER,
    FOREIGN KEY (ship_id) REFERENCES ships(ship_id)
);

-- Maps table
CREATE TABLE maps (
    map_id INTEGER PRIMARY KEY AUTOINCREMENT,
    map_name VARCHAR(100),
    treasure_location VARCHAR(100)
);

-- Routes table
CREATE TABLE routes (
    route_id INTEGER PRIMARY KEY AUTOINCREMENT,
    ship_id INTEGER,
    start_location VARCHAR(100),
    end_location VARCHAR(100),
    distance_km INTEGER,
    FOREIGN KEY (ship_id) REFERENCES ships(ship_id)
);
-- Ships
INSERT INTO ships (ship_name, ship_type) VALUES
('The Black Pearl', 'Frigate'),
('The Queen Anne''s Revenge', 'Galleon'),
('The Flying Dutchman', 'Man-of-war'),
('The Sea Serpent', 'Barque');

-- Crew
INSERT INTO crew (name, rank, ship_id) VALUES
('Captain Blackbeard', 'Captain', 1),
('Edward Teach', 'First Mate', 1),
('Anne Bonny', 'Pirate', 2),
('Calico Jack', 'Pirate', 3),
('Bartholomew Roberts', 'Pirate', 4);

-- Maps
INSERT INTO maps (map_name, treasure_location) VALUES
('Golden Cove', 'Skull Island'),
('Buried Treasure', 'Treasure Island'),
('Black Sands', 'Pirate Cove'),
('Lost Gold', 'Golden Shore');

-- Routes
INSERT INTO routes (ship_id, start_location, end_location, distance_km) VALUES
(1, 'Port Royal', 'Skull Island', 200),
(2, 'Nassau', 'Treasure Island', 500),
(3, 'Port of Spain', 'Pirate Cove', 800),
(4, 'Havana', 'Golden Shore', 650);
SELECT * FROM ships;
SELECT * FROM crew;
SELECT * FROM maps;
SELECT * FROM routes;
SELECT name, rank FROM crew;
SELECT ship_name, ship_type FROM ships;
SELECT map_name, treasure_location FROM maps;
SELECT c.name, s.ship_name
FROM crew c
JOIN ships s ON c.ship_id = s.ship_id;
SELECT start_location, end_location, distance_km FROM routes;
-- Longest journey:
SELECT start_location, end_location, distance_km
FROM routes
ORDER BY distance_km DESC
LIMIT 1;
SELECT rank, COUNT(*) AS number_of_pirates
FROM crew
GROUP BY rank;
SELECT m.map_name
FROM maps m
JOIN routes r ON m.treasure_location = r.end_location
JOIN ships s ON r.ship_id = s.ship_id
WHERE s.ship_name = 'The Black Pearl';
SELECT s.ship_name, COUNT(c.crew_id) AS crew_count
FROM ships s
JOIN crew c ON s.ship_id = c.ship_id
GROUP BY s.ship_name
ORDER BY crew_count DESC
LIMIT 1;
