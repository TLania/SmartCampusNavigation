Smart Campus Navigation and Facility Analytics System
CSCE 2110 Project 2 - Final Submission

PURPOSE
````````````````````````````````````````````````````````````````````````
A program loads a small campus dataset from four text files, allowing users to explore it through a menu-driven interface.

   - Facilities are organized using a custom hash table with separate chaining, keyed by facility ID, which enables efficient ID-based searches.
    Facilities can also be searched by name or category, and a category report shows how many facilities are in each category and what percentage of all facilities that is.
  - Buildings and their interconnections are represented as an undirected graph using adjacency lists.
    Users can perform a breadth-first search (BFS) to list all reachable buildings from a chosen starting point, along with their respective distances.
    A shortest-path search (BFS) shows the route with the fewest connections between two buildings, and a connectivity report summarizes degrees, isolated buildings and connected components.
  - Departments are structured in a general tree format, allowing any department to have multiple sub-departments.
    The tree can be displayed in a preorder traversal, and users can search for and add departments directly from the menu.
    The tree can also be displayed in postorder and level-order, and department statistics give the total, the number of leaf departments and the tree height.
 
Every file is checked while loading. A rejected record prints a warning with
the file name, line number and reason, and each file prints a summary line.

BUILD AND RUN
````````````````````````````````````````````````````````````````````````
From the Project2 folder:

  Build:        g++ -Iinclude -o campus src/*.cpp
  Run:          ./campus
  Run with     ./campus testdata/case1_bad_records
  another
  data folder:

The data-directory argument is optional. If not provided, the program will look for four specific files in the data/ folder: buildings.txt, connections.txt, facilities.txt, and departments.txt.
 Any file that fails to open will be reported and treated as empty.

MENU Final
````````````````````````````````````````````````````````````````````````
   1. View all facilities
   2. Search facility by ID
   3. Search facility by name
   4. Search facility by category
   5. View campus graph
   6. Display graph counts and degrees
   7. Find reachable buildings (BFS)
   8. Find shortest path (BFS)
   9. Add department
  10. Search department
  11. Display department hierarchy
  12. Preorder traversal
  13. Postorder traversal
  14. Level-order traversal
  15. Department statistics
  16. Facility category report
  17. Graph connectivity report
  18. Exit            (0 also exits)

Notes on input:
  - IDs and names are matched without regard for capitalization, and leading and trailing spaces are disregarded. Spaces within a name are preserved.
  - A facility ID follows the format F followed by three digits (e.g., F004).
  - Name and category searches need the complete name or category; part of one does not match. Every match is listed in file order with a count.
  - Names may contain spaces; however, a blank name results in an error and returns to the menu.
    Invalid menu input (including blank input, letters, or out-of-range values) triggers an error message, and the menu is displayed again.
  - Departments added through the menu exist only in memory; the file departments.txt remains unchanged. If the tree is empty, the new department will become the root without prompting for a parent.

DIRECTORY LAYOUT
````````````````````````````````````````````````````````````````````````
  include/             Header files
  src/                 Source files, including main.cpp
  data/                Four provided starter files
  testdata/            Our test files, one folder per case:
      case1_bad_records            Every kind of bad record
      case2_missing_files          Connections.txt and facilities.txt missing
      case3_collision              IDs that collide in the hash table and a duplicate ID
      case3b_collision_no_duplicate  Same without the duplicate
      case4_components             Several connected components
      case5_empty_tree            No departments
      case6_root_only              A tree with only the root
      case7_facility_search        Facilities that share a name, name and category searches
      case8_category_report        Category capitalization differences and a rejected record
      case9_empty_facilities       An empty facilities.txt
  README.txt           This file
  design_document.txt  Data structures and design decisions
  test_results.txt     Recorded tests
  CONTRIBUTIONS.txt    Which parts are who's and shared work
  .gitignore           Excludes executables, object files and editor files

SOURCE MODULES
````````````````````````````````````````````````````````````````````````
  main.cpp             Reads the data-directory argument, loads the files in order (buildings, connections, facilities, departments) and runs the menu.
  Utils                Shared text helpers: trim, upper-casing, splitting a line on '|', skipping blank and comment lines.
  Facility             Facility record.
  FacilityManager      Loads and validates facilities.txt, keeps the list of facilities, and searches by ID through the hash table, by name and category, and prints the category report.
  HashTable            Custom hash table, separate chaining, keyed by ID.
  CampusGraph          Loads buildings and connections, stores the graph, displays it, and runs BFS and the connectivity report.
  DepartmentNode       One department in the tree.
  DepartmentTree       Loads departments.txt, adds and searches departments, displays the hierarchy, runs the preorder, postorder and level-order traversals, and reports department statistics.

HASH FUNCTION AND COLLISION STRATEGY
````````````````````````````````````````````````````````````````````````
The hash table is keyed by the facility ID, trimmed and converted to uppercase.
  Hash function (DJB2 style, unsigned 64-bit):  hash = 5381; for each character c:  hash = hash * 33 + c
  Bucket:                                         index = hash % capacity
The capacity is 13, a prime set by the constant DEFAULT_HASH_CAPACITY.
Collisions use separate chaining: each bucket is a linked list and a new key is added at the end of its chain, so the table never fills up.
A collision is counted when an accepted insertion lands in a bucket that already holds an entry. A rejected duplicate ID adds nothing to the count.
The facilities.txt summary line shows the capacity, the number of entries and the number of collisions.
 
GRAPH REPRESENTATION
````````````````````````````````````````````````````````````````````````
The campus graph is undirected and stored as adjacency lists: list i holds the positions of the neighbors of building i,
in the order the connections were accepted. Each connection is stored at both ends and counted once.
BFS reachability and the shortest path use a queue and a vector. The neighbor order decides which of two equally short routes is shown.
Section 3 of design_document.txt explains why adjacency lists were chosen.

TESTING
````````````````````````````````````````````````````````````````````````
test_results.txt lists each test with its input, expected result, testing result and pass or fail. 
Each test can be repeated by running the program with the data folder shown for that test and typing the listed input.
