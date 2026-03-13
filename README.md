class Node(object):
    def __init__(self, data):
        self.data = data
        self.next = None

class LinkedList(object):
    def __init__(self):
        self.head = None

    def insert(self, item):
        """Insert at the end of the linked list"""
        new_node = Node(item)

        if self.head is None:   # empty list
            self.head = new_node
        else:
            temp = self.head
            while temp.next is not None:
                temp = temp.next
            temp.next = new_node

        print "Inserted:", item

    def delete(self, item):
        """Delete the first occurrence of item"""
        temp = self.head

        # empty list
        if temp is None:
            print "List is empty"
            return

        # if deleting head node
        if temp.data == item:
            self.head = temp.next
            print "Deleted:", item
            return

        # search for node to delete
        prev = None
        while temp is not None and temp.data != item:
            prev = temp
            temp = temp.next

        # item not found
        if temp is None:
            print "Item not found"
            return

        # unlink node
        prev.next = temp.next
        print "Deleted:", item

    def display(self):
        """Display the linked list"""
        temp = self.head

        if temp is None:
            print "List is empty"
            return

        print "List:",
        while temp is not None:
            print temp.data,
            temp = temp.next
        print ""

# ---------------- Main Program ----------------
ll = LinkedList()

ll.insert(10)
ll.insert(20)
ll.insert(30)

ll.display()
ll.delete(20)
ll.display()

ll.delete(50)   # not in list
 
📌 Output Example
Inserted: 10
Inserted: 20
Inserted: 30
List: 10 20 30
Deleted: 20
List: 10 30
Item not found

# psychic-rotary-phone
Practical program 
