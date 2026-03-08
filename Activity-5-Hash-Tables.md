# Activity 5 Hash Tables
  Here is the code for my hash table implementation. In main you'll see the different testing I did with each of the tables as well as their respective outputs for the experimental analysis.
``` C++
#include <iostream>
#include <vector>
#include <list>
#include <string>
#include <sstream>
#include <iomanip>
#include <cstdlib>
#include <ctime>
using namespace std;

class HashTable {
private:
    vector<list<pair<string, int>>> table; //each index will be a bucket
    int currentSize;
    int capacity;
    int collisionCount;

    //converts a string key into an index within the table
    int hashFunction(const string& key) const {
        /*polynomial hashing: hash = hash * prime + char
            31 is our prime to reduce collision probability

        */
        const int prime = 31;
        long long hash = 0;

        for (char c : key) {
            hash = hash * prime + c;
        }
        // % used to fit hash within the tables capacity.
        return hash % capacity;
    }
    //resizing function: when load factor becomes to large
    void rehash() {
        int oldCapacity = capacity;
        capacity = capacity * 2;
        //double the capacity

        vector<list<pair<string, int>>> oldTable = table; //save old table
        table.clear();  //create a new empty table
        table.resize(capacity);
        //reset counters
        currentSize = 0;
        collisionCount = 0;
        //reinsert and rehash
        for (auto& bucket : oldTable) {
            for (auto& element : bucket) {
                insert(element.first, element.second);
            }
        }
    }

public:
    //table constructor sets counters to zero
    HashTable(int size = 11) {
        capacity = size;
        table.resize(capacity);
        currentSize = 0;
        collisionCount = 0;
    }


    void insert(const string& key, int value) {

        int index = hashFunction(key);

        // check if key already exists
        for (auto& pair : table[index]) {
            if (pair.first == key) {
                pair.second = value;
                return;
            }
        }
        //if the bucket already contains elements we count the collision
        if (!table[index].empty()) {
            collisionCount++;
        }
        //use push_back to insert a new-key value pair into the bucket
        table[index].push_back({key, value});
        currentSize++;
        //check if we need to resize

        if (loadFactor() > 0.75) {
            rehash();
        }
    }
    /*searches the bucket and removes the element if the key is found, returns true is successfully removed
    *returns false if the key isn't found
    *
     */

    bool remove(const string& key) {

        int index = hashFunction(key);

        for (auto it = table[index].begin(); it != table[index].end(); ++it) {
            if (it->first == key) {
                table[index].erase(it);
                currentSize--;
                return true;
            }
        }

        return false;
    }

    /*look through the appopriate bucket to find the requested key
    * return the value if found return -1 if key does not exist
    *
    */
    int search(const string& key) const {

        int index = hashFunction(key);

        for (auto& pair : table[index]) {
            if (pair.first == key) {
                return pair.second;
            }
        }

        return -1; // not found
    }
    //how full table is
    double loadFactor() const {
        return (double)currentSize / capacity;
    }

    int size() const {
        return currentSize;
    }

    bool isEmpty() const {
        return currentSize == 0;
    }

    void printTable() const {

        for (int i = 0; i < capacity; i++) {
            cout << i << ": ";

            for (auto& pair : table[i]) {
                cout << "(" << pair.first << "," << pair.second << ") ";
            }

            cout << endl;
        }
    }

    int getCollisionCount() const {
        return collisionCount;
    }
//for recording maximum bucket size.
    int getMaxBucketSize() const {

        int maxSize = 0;

        for (auto& bucket : table) {
            if (bucket.size() > maxSize) {
                maxSize = bucket.size();
            }
        }

        return maxSize;
    }
//for recording average bucket size
    double averageBucketLength() const {

        int usedBuckets = 0;
    //dont want to count empty buckets
        for (auto& bucket : table) {
            if (!bucket.empty()) {
                usedBuckets++;
            }
        }

        if (usedBuckets == 0) return 0;

        return (double)currentSize / usedBuckets;
    }

    int getCapacity() const {
        return capacity;
    }
};


//function to make random strings
string randomString(int length) {
    string s = "";
    static const char alphabet[] =
        "abcdefghijklmnopqrstuvwxyz";

    for (int i = 0; i < length; i++) {
        s += alphabet[rand() % 26];
    }

    return s;
}

//function to create sequential keys
void generateSequentialKeys(HashTable& ht, int count)
{
    for (int i = 1; i <= count; i++)
    {
        string key = "student" + to_string(i);
        ht.insert(key, i);
    }
}

//generates same prefix key like data_0000, data_0001 ,etc
void generatePrefixKeys(HashTable& ht, int count)
{
    for (int i = 1; i <= count; i++)
    {
        stringstream ss;

        // creates padded numbers like 0001, 0002
        ss << "data_" << setw(4) << setfill('0') << i;

        string key = ss.str();

        ht.insert(key, i);
    }
}




int main() {

    srand(time(0));

    HashTable ht;
    HashTable ht_seq;
    HashTable ht_pref;

    // Insert 100 random keys
    for (int i = 0; i < 100; i++) {
        string key = randomString(5);
        ht.insert(key, i);
    }
    cout << "\nRandom Key Test\n";
    cout << "Capacity: " << ht.getCapacity() << endl;
    cout << "Number of elements: " << ht.size() << endl;
    cout << "Load factor: " << ht.loadFactor() << endl;
    cout << "Total collisions: " << ht.getCollisionCount() << endl;

    cout << "Max bucket size: " << ht.getMaxBucketSize() << endl;
    cout << "Average bucket length: " << ht.averageBucketLength() << endl;

    //Sequential keys test
    cout << "\nSequential key test\n";
    generateSequentialKeys(ht_seq, 100);
    cout << "Capacity: " << ht_seq.getCapacity() << endl;
    cout << "Number of elements: " << ht_seq.size() << endl;
    cout << "Load factor: " << ht_seq.loadFactor() << endl;
    cout << "Total collisions: " << ht_seq.getCollisionCount() << endl;

    cout << "Max bucket size: " << ht_seq.getMaxBucketSize() << endl;
    cout << "Average bucket length: " << ht_seq.averageBucketLength() << endl;

    //Prefix keys
    cout << "\nPrefix key test\n";
    generatePrefixKeys(ht_pref, 100);
    cout << "Capacity: " << ht_pref.getCapacity() << endl;
    cout << "Number of elements: " << ht_pref.size() << endl;
    cout << "Load factor: " << ht_pref.loadFactor() << endl;
    cout << "Total collisions: " << ht_pref.getCollisionCount() << endl;

    cout << "Max bucket size: " << ht_pref.getMaxBucketSize() << endl;
    cout << "Average bucket length: " << ht_pref.averageBucketLength() << endl;



    // Search test
    cout << "\nSearching tests\n";

    ht.insert("student1", 100);
    cout << "student1 : " << ht.search("student1") << endl;
    // ghost has no insert
    cout << "ghost : " << ht.search("ghost") << endl;

    // Remove test
    cout << "\nRemoving student1\n";
    ht.remove("student1");
    // -1 means student not found
    cout << "student1 : " << ht.search("student1") << endl;

    return 0;
}
```
The results I found were not quite what I expected. I assumed that the rolling hash method would have been more effective at preventing collisions for the random keys test than the prefixed keys or sequential keys test but
 I got the opposite result. I did a few reruns but in those cases the the results were similar. With a table size of 100 I saw around 20 collisons for the random key test and one to two for the prefixed and sequential key tests. I think that the small hash table size is
 is what is contributing to this visable lack of efficenty between the random key test and other types of keys.
<img width="712" height="787" alt="Screenshot 2026-03-08 130743" src="https://github.com/user-attachments/assets/0fef3136-1e2b-44ce-b231-4908f7116d92" />

I went and reran the code increaseing the table size to 1000. The results were more similar to what I was expecting. Where each type of key was getting a similar amount of collisions and the average bucket lengths were becoming closer values.


<img width="650" height="746" alt="Screenshot 2026-03-08 130349" src="https://github.com/user-attachments/assets/511b8115-3e74-4758-a751-dc2d2dc3ca23" />

