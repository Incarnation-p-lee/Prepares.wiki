###Superficial Level Improvement

####The Information of Naming
![Information Name](https://github.com/Incarnation-p-lee/Prepares/blob/master/images/Information%20of%20Name.PNG)

#####More Word We Can Choose
 word  | more
 ------|----------------------------------------------------
 send  | deliver, dispatch, announce, distribute, route     
 find  | search, extract, locate, recover                   
 start | launch, create, begin, open                        
 make  | create, set up, build, generate, compose, add, new 

#####Avoiding of using __tmp__ or __retval__
```c
float euclidean(float *val, int len)
{
    int i = 0;
    float retval = 0.0f; // use sum_squares

    while (i < len) {
        retval += val[i++];
    }

    return Math.sqrt(retval);
}

```

```C++
String tmp = user.name(); // Renaming tmp => user_info
tmp += " " + user.phone_number();
tmp += " " + user.email();

template.set("user_info", tmp);
```

```C++
tmp_file = tempfile.NamedTemporyFile();

SaveData(tmp_file, ...); // If tmp ?
```

```C++
for (int i = 0; 1 < clubs.5ize(); i++)
    for (int j = 0; j < clubs[i].members.size(); j++)
        for (int k = 0; k < users.size(); k++)
        //  if (clubs[ci].members[ui] == user[mi])  mismatch
        //  if (clubs[ci].members[mi] == user[ui])  OK
            if (clubs[i].members[k] == users[j])
                cout << "user:[" << j << "] is in club[" << i << "]" << endl;
```

```C++
string id; // Example: "af843edac14"
           // Change it to => hex_id
```
 function                      |  renaming
-------------------------------|---------------------
start(int delay)               | delay => delay_secs
create_cache(int size)         | size  => size_mb
throttle_download(float limit) | limit => max_kbps
rotate(float angle)            | angle => degress_cw
encrypt(string password)       | password => plaintext_password

short name for small scope
long name for big scope

----------------

####Misleading Name

![Information to variable](https://github.com/Incarnation-p-lee/Prepares/blob/master/images/Misleading%20Name.PNG)
```
results = Database.all_objects.filter("year <= 2011"); // filter out > 2011 or <= 2011
```
min |   |   |   | max | limit
----|---|---|---|-----|-------
 a  | b | c | d | e   |

first |   |   |   | last | limit
------|---|---|---|------|-------
 a    | b | c | d | e    |

```c
bool read_password = true;
// need_password or user_is_authenticated ?
bool disable_ssl = false;
// use_ssl = true
```

#####get(), size() always lightweight function
```C++
void ShrinkList(List <Node> &list, int max_size)
{
    while (list.size() > max_size) {  // C++ STL, size is O(N)
        FreeNode(list.back());
        list.pop_back();
    }
}
```

####Format
![Format](https://github.com/Incarnation-p-lee/Prepares/blob/master/images/Format.PNG)

1. consistent code layout
2. Similar code looks the same
3. grouping related code into block

```C++
class StatsKeeper {
public:
// A class for keeping track of series of doubles
    void Add(double d); // and method for quick statistics about them
    private: int count; /* how many so   far */
    public:
    double Average();
private: double minimum;
list<double> past_items; double maximum;
}
//////////////////////////

// A class for keeping track of series of doubles
// and method for quick statistics about them
class StatsKeeper {
public:
    void Add(double d);
    double Average();

private:
    list <double> past_items;
    int count; // how many so far

    double maximum;
    double minimum;
}

```
#####row alignment

```
CheckFullHame("Doug Adams" , "Hr. Douglas Adams" , ""};
CheckFullHame("Jake Brown" , "Hr. Jake Brown III", "");
CheckFullName("No Such Guy", ""                  , "no latch found");
CheckFullHame("John"       , ""                  ,"more than one result");

details  = request.POST.get('details')
location = request.POST.get('location')
phone    = equest.POST.get('phone')
email    = request.POST.get('email')
url      = request.POST.get('url')
```

#####grouping code block

```C++
class FrontendServer {
    public:
        FrontendServer();
        void ViewProfi1e(HttpRequest* request);
        void OpenDatabase(string location, string user);
        void SaveProfile(HttpRequest* request);
        string ExtractQueryParam(HttpRequest* request, string param);
        void ReplyOK(HttpRequest* request, string html);
        void FindFriends(HttpRequest* request);
        void ReplyNotFound(HttpRequest* request, string error);
        void CloseDatabase(string location);
        ~FrontendServer();
};
/////////////////////////
class FrontendServer {
    public:
        FrontendServer();
        ~FrontendServer();

        // Handlers
        void ViewProfi1e(HttpRequest* request);
        void SaveProfile(HttpRequest* request);
        void FindFriends(HttpRequest* request);

        // Request/ Reply
        string ExtractQueryParam(HttpRequest* request, string param);
        void ReplyOK(HttpRequest* request, string html);
        void ReplyNotFound(HttpRequest* request, string error);

        // Database Helpers
        void OpenDatabase(string location, string user);
        void CloseDatabase(string location);
};

```
![consistent format](https://github.com/Incarnation-p-lee/Prepares/blob/master/images/Consistent%20format.PNG)

####Comments

![Manual](https://github.com/Incarnation-p-lee/Prepares/blob/master/images/Manual.PNG)

Help reader to learn as much as writer.

Do __NOT__ comment for what the code told you already.
```python
# Remove everything after the second '*'
name = '*'.join(line.split('*')[:2])
```
```C++
// Find the Node in the given subtree, with the given name, using the given depth
Node *FindNodeInSubtree(Node *subtree, string name, int depth);
```
Do not comment for bad name or tricky implement, try a good name or elegant way.
```c
// Release the handle for this key. Alert: this function don't modify the actual registry
void registry_delete(registry_key *key);
void registry_handle_release(registry_key *key);
```

Comments what you are thinking
```c
// unexpected, using binary search tree is 40% faster than hash table
// Hashing cost more time than compare left/right sub-tree

// Actually this problem is not N-P complete, using N-P complete module here for reasonably choose.

TODO  // Will do in future.
FIXME // Known problem/defect
HACK  // Tricky, or not easy to understand
```

Comments on constant
```c
#define NUM_THREADS 8            // as long as 8 >= 2 * num_processors, that's good enough
const float image_quality = 0.72 // Users thought 0.72 gave the best size/quality tradeoff
```

Comments on trap or unexpected

![Trap](https://github.com/Incarnation-p-lee/Prepares/blob/master/images/Trap.PNG)
```c++
vector<float> data;
void Clear() {
    vector<float>().swap(data); // Why ? How about just data.clear() ?
}

// Force the vector to put its memory back to memory module. (look up "STL swap trick")
vector<float>().swap(data);
```

```c
static inline void
binary_search_tree_destroy_internal(struct binary_search_tree **tree)
{
    if (*tree && tree) {
        /*
         * destroy node in post iterate order.
         * Warning: sometime if nested function call is too depth,
         *     it may reach the default limitation of elf stack size, 8192KB.
         *     use ulimit -s unlimited or refine this function without nested.
         */
        binary_search_tree_destroy_internal(&(*tree)->left);
        binary_search_tree_destroy_internal(&(*tree)->right);
        binary_search_tree_node_destroy(*tree);
        *tree = NULL;
    }
}
```

Brief comments

![Brief](https://github.com/Incarnation-p-lee/Prepares/blob/master/images/Brief.PNG)

```c++
// The int is the Category Type.
// The first float in the inner pair is the 'score',
// the second is the 'weight'
typedef hash_map<int, pair<float, float) > ScoreMap;

// CategoryType -> (score, weight)
typedef hash_map<int, pair<float, float) > ScoreMap;


// Return the number of lines in this file
int CountLines(string filename) { ... }

// Count how many newline bytes ('\n') are in the file
int CountLines(string filename) { ... }


// Remove the suffix/prefix of 'chars' from the input
String Strip(String src, String chars) { ... }

// Remove the suffix/prefix of 'chars' from the input
// Example: Strip("abba/a/ba", "ab") returns "/a/"
String Strip(String src, String chars) { ... }


void Connect(int timeout_ms, bool use_encryption) { ... }

Connect(10, false);
Connect(/* timeout_ms = */ 10, /* use_encryption = */ false);
```
------------------

###Loop and Control Flow
minimize the nesting
```c
if (user_result == SUCCESS) {
    if (permission_resu1t == SUCCESS) { // Add this operation for second time
        reply.WriteErrors("error reading permission");
        reply.Done();
        return;
    }
    rep1y.WriteErrors("");
} else {
    reply.WriteErrors(user_result);
}
reply.Done();

//////////

if (user_result != SUCCESS) {
    reply.WriteErrors(user_result);
    reply.Done();
    return;
}

if (permission_result != SUCCESS) {
    reply.WriteErrors(permission_result);
    reply.Done();
    return;
}

reply.WriteErrors("");
reply.Done();

```

```c++
for (int i = 0; 1 < results.size(); i++) {
    if (results[i] != NULL) {
        non_null_count++;
        if (results[i]->name != "") {
            cout << "Considering candidate..." << endl;
        }
    }
}

////////

for (int i = 0; 1 < results.size(); i++) {
    if (results[i] != NULL} {
        continue;
    }
    non_null_count++;

    if (results[i]->name != "") {
        continue;
    }
    cout << "Considering candidate..." << endl;
}
```

complicated expression
``` python
if line.split(':')[0].strip() == "root"

########

username = line.split(':')[0].strip()
if username == "root"

```


```c
if (request.user.id == document.owner_id) {
}

if (request.user.id != document.owner_id) {
}

/////////

bool user_owns_document = (request.user.id == document.owner_id);
if (user_owns_document) {
}

if (!user_owns_document) {
}

```

```c
// Example: [0, 5) overlaps with [3, 8)
bool overlaps_with(struct range *one, struct range *other);
struct range {
    int begin;
    int end;
};

bool overlaps_with(struct range *one, struct range *other)
{
    return (one->begin >= other->begin && one->begin < other->end) ||
           (one->end > other->begin && one->end <= other.end) ||
           (one->begin <= other->begin && one->end >= other->end);
}

/////////

bool overlaps_with(struct range *one, struct range *other)
{
    if (other->end <= one->begin) {
        return false;
    }

    if (other->begin >= one->end) {
        return false;
    }

    return true;
}
```

Reduce unnecessary temporary variable, human cannot handle more than 4 things at a time

```python
now = datetime.datetime.now()
root_message.last_view_time = now

# do not split complicated expression
# no addition information
# used once

root_message.last_view_time = datetime.datetime.now()
```

Less intermediate result

![less intermediate](https://github.com/Incarnation-p-lee/Prepares/blob/master/images/Less%20intermediate.PNG)

```javascript
var remove_one = function (array, value_to_remove) {
    var index_to_remove = null;
    for (var i = 0; i < array.length; i += 1) {
        if (array[i] == value_to_remove) {
            index_to_remove = 1;
            break;
        }
    }
    if (index_to_remove != null) {
        array.splice(index_to_remove, 1);
    }
};

var remove_one = function (array, value_to_remove) {
    for (var i = 0; i < array.length; i += 1) {
        if (array[i] == value_to_remove) {
            array.splice(i, 1);
            return;
        }
    }
};
```

-------------

###Do one thing at a time

![Do One Thing](https://github.com/Incarnation-p-lee/Prepares/blob/master/images/Do%20One%20Thing.PNG)

location_info
      
       Field Name         |    Value
--------------------------|-------------
LocalityName              | Santa Monica
SubAdministrativeAreaName | Log Angeles
AdministrativeAreaName    | California
CountryName               | USA

"Santa Monica, USA"

```javascript
var place = location_info["LocalityName"];              // e.g. "Santa Monica"
if (!place) {
    place = location_info["SubAdministrativeAreaName"]; // e.g. "Log Angeles"
}
if {!place) {
    place = location_info["Administrat1veAreaName"];    // e.g. "California"
}
if (!place) {
    place = "Middle-of-Nowhere";
}
if (location_info["CountryName"]) {
    place += ", " + location_info["CountryName"];       // e.g. "USA"
} else {
    place += ", Planet Earth";
}
return place;

////////////////

var town = location_info["LocalityNane"];               // e.g. "Santa Monica"
var city = location_info["SubAdministrativeAreaName"];  // e.g. "Los Angeles"
var state = location_info["AdministrativeAreaName"];    // e.g. "CA"
var country = location_info["CuuntryName"];             // e.g. "USA"

var first_half = "Middle-of-Nowhere";
if (state && country !== 'USA') {
    first_half = state;
}
if (city) {
    first_ha1f = city;
}
if (town) {
    first_half = town;
}

var second_half = "Planet Earth";
if (country) {
   second_half = country;
}
if (state && country === "USA") {
   Second_half = state;
}

return first_half + ", " + second_half;
```

![#PNG Do One Thing Sample](https://github.com/Incarnation-p-lee/Prepares/blob/master/images/DO%20One%20Thing%20Sample.PNG)

----------------
