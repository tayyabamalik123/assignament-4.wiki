
package stack;


public class Queue { public int[] Q=new int[10]; public int front; public int rear;


public Queue(){

    front=rear=-1;

}

public void EnQueue(int d){


    if(front==-1)

    {

        front=0;

    }

    if(rear==10-1)


    {

        System.out.println("Overflow occure");

    }


    else

    {

        this.rear=this.rear+1;

        this.Q[this.rear]=d;

    }

}


public int DeQueue(){


    int n=0;


    if(front==-1 || front>rear)

    {

        System.out.println("underflow occure");

    }

    else

    {

        n=Q[this.front];

        this.front=this.front+1;

    }

    return n;


}

public void display(){

    System.out.println("Queue is as under:");


    for(int i=front;i<=rear;i++)

    {

       System.out.print(Q[i] + " ");

    }

    System.out.println();


}


public static void main(String[] args){

    Queue QObj=new Queue();


    QObj.EnQueue(120);

    QObj.EnQueue(240);

    QObj.display();


    QObj.DeQueue();

    QObj.display();

}


}

