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


----------------

