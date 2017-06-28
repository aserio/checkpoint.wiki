# Supported APIs

There are two use-cases that I am have thought of:
*     ...code...
      int a, b, c;
      Checkpoint<> check;
      store(check, a, b, c);
      ...code...
*     ...code...
      int a, b, c;
      Checkpoint<> check1;
      Checkpoint<> check2;
      Checkpoint<> check3;
      store(check1, a);
      ...code...
      store(check2, b);
      ...code...
      store(check3, c);
      ...code...

I do not currently support calling store multiple times on a checkpoint. Enabling this functionality would result in multi-threading issues. 