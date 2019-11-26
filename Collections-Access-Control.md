
There are three types of access modes for a collection.
1. **private** - Accessible only by it's owner
2. **share_with_group** - Accessible for collection owner and the users who are part of the owner's userGroup.
3. **public** - Accessible only by all users


### Detailed info
1. private
    - Access Control
        - The collection will only be accessible(READ&WRITE) by the owner and Admin user. It won't accessible for others.
    - Syncing
        - Collection will sync to other setups wherever the collection owner exists. Eg: if Abhinav creates collections in staging, and he has an account in pre-staging and doesn't have in prod setups. Then the collection will only sync to pre-staging and it won't sync to prod setups.
2. share_with_group
    - Access Control
        - The collection will accessible(READ&WRITE) by the owner, Admin and the users who are part of collection owner userGroup. It won't accessible for otherGroup users.
    - Syncing
        - Collection will sync to all setups wherever the userGroup exists.
3. public
    - Access Control
        - Owner, Admin and users who are part of collection owner userGroup will get READ & WRITE access.
        - Other users will get only READ access.
    - Syncing
        - All setups should have a default user say default-user@nference.net
        - The collection will sync to all setups with the default user

### How to specify access mode while creating a collection.
If you don't specify any acl while creating a collection, the default access mode set to `share_with_group`
You can specify the acl in create_token_collection API and zip/csv file.

#### 1. create_token_collection API
Ref: https://preview.nferx.com/api/create_token_collection?tokens=test,test1&title=MyVisitedCountriesNov26&access_mode=private

#### 2. csv/zip file
You can add a row in CSV file with `@access_mode`
```
@title, MyVisitedCountriesNov26
@access_mode, private/share_with_group/public
token
Singapore
USA

```

### How to change access_mode of a collection.
#### public to private or public to share_with_group
This operation is not permitted. We can't update the access_mode once it's set to public

#### Allowed operations
1. `share_with_group` to `private`
2. `share_with_group` to `public`
3. `private` to `share_with_group`
4. `private` to `public`

API: https://preview.nferx.com/api/update_collection_info?id=user-my-visited-countries&access_mode=private