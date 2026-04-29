# zeinaaaa#include <stdio.h>
#include <string.h>

#define CAPACITY 5

typedef struct {
    char data[CAPACITY];
    int start;
    int end;
    int size;
} RingBuffer;

void setup(RingBuffer *rb) {
    rb->start = 0;
    rb->end = 0;
    rb->size = 0;
}

int full(RingBuffer *rb) {
    return rb->size == CAPACITY;
}

int empty(RingBuffer *rb) {
    return rb->size == 0;
}

void add(RingBuffer *rb, char value) {
    if (full(rb)) {
        printf("Buffer Overflow\n");
        return;
    }
    rb->data[rb->end] = value;
    rb->end = (rb->end + 1) % CAPACITY;
    rb->size++;
}

char removeItem(RingBuffer *rb) {
    if (empty(rb)) {
        printf("Buffer Underflow\n");
        return '\0';
    }
    char value = rb->data[rb->start];
    rb->start = (rb->start + 1) % CAPACITY;
    rb->size--;
    return value;
}

int main() {
    RingBuffer rb;
    setup(&rb);

    char username[100];

    printf("Enter your name: ");
    fgets(username, sizeof(username), stdin);
    username[strcspn(username, "\n")] = 0;

    strcat(username, "CE-ESY");

    for (int i = 0; i < strlen(username); i++) {
        add(&rb, username[i]);
    }

    printf("Output: ");
    while (!empty(&rb)) {
        printf("%c", removeItem(&rb));
    }

    printf("\n");
    return 0;
}
