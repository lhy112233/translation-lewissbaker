# C++ Coroutines: Understanding the Compiler Transform  
# C++ 协程：理解编译器转换过程（中英对照摘要版）

---

## 📌 目录

  
- [Introduction](#Introduction)
- [Setting the Scene](#Setting-the-Scene)
- [Defining the task type](#Defining-the-task-type)
- [Step 1: Determining the promise type](#step1)
- [Step 2: Creating the coroutine state](#step2)
- [Step 3: Call get_return_object](#step3)
- [Step 4: The initial-suspend point](#step4)
- [Step 5: Recording the suspend-point](#step5)
- [Step 6: Implementing coroutine_handle::resume() and coroutine_handle::destroy()](#step6)
- [Step 7: Implementing coroutine_handle<Promise>::promise() and from_promise()](#step7)
- [Step 8: The beginnings of the coroutine body](#step8)
- [Step 9: Lowering the co_await expression](#step9)
- [Step 10: Implementing unhandled_exception()](#step10)
- [Step 11: Implementing co_return](#step11)
- [Step 12: Implementing final_suspend()](#step12)
- [Step 13: Implementing symmetric-transfer and the noop-coroutine](#step13)
- [One last thing](#One-last-thing)
- [Tying it all together](#Tying-it-all-together)

---

- [引言](#Introduction)
- [场景设定](#Setting-the-Scene)
- [定义 task 类型](#Defining-the-task-type)
- [步骤 1：确定 promise 类型](#step1)
- [步骤 2：创建协程状态](#step2)
- [步骤 3：调用 get_return_object](#step3)
- [步骤 4：初始挂起点（initial suspend）](#step4)
- [步骤 5：记录挂起点](#step5)
- [步骤 6：实现 coroutine_handle::resume() 与 coroutine_handle::destroy()](#step6)
- [步骤 7：实现 coroutine_handle<Promise>::promise() 与 from_promise()](#step7)
- [步骤 8：协程体的开始执行](#step8)
- [步骤 9：co_await 表达式的降级实现](#step9)
- [步骤 10：实现 unhandled_exception()](#step10)
- [步骤 11：实现 co_return](#step11)
- [步骤 12：实现 final_suspend()](#step12)
- [步骤 13：实现对称转移（symmetric transfer）与空操作协程（noop coroutine）](#step13)
- [补充说明](#One-last-thing)
- [整体串联与总结](#Tying-it-all-together)
---

<a id="Introduction"></a>
## Introduction 

    
Previous blogs in the series on “Understanding C++ Coroutines” talked about the different kinds of transforms the compiler performs on a coroutine and its `co_await`, `co_yield` and `co_return` expressions. These posts described how each expression was lowered by the compiler to calls to various customisation points/methods on user-defined types.  

- [1.Coroutine Theory](https://lewissbaker.github.io/2017/09/25/coroutine-theory)
- [2.C++ Coroutines: Understanding operator co_await](https://lewissbaker.github.io/2017/11/17/understanding-operator-co-await)
- [3.C++ Coroutines: Understanding the promise type](https://lewissbaker.github.io/2018/09/05/understanding-the-promise-type)
- [4.C++ Coroutines: Understanding Symmetric Transfer](https://lewissbaker.github.io/2020/05/11/understanding_symmetric_transfer)
  
>在“理解 C++ 协程”系列之前的文章中，我们讨论了编译器对协程以及其 `co_await`、`co_yield` 和 `co_return` 表达式所执行的不同类型的转换。这些文章解释了编译器是如何将这些表达式降级为对用户自定义类型上的各种定制点（customisation points）或成员函数的调用。  

>- [1.协程理论](https://lewissbaker.github.io/2017/09/25/coroutine-theory)
>- [2.C++协程：理解 `co_await` 操作符](https://lewissbaker.github.io/2017/11/17/understanding-operator-co-await)
>- [3.C++协程：理解 `promise` 类型](https://lewissbaker.github.io/2018/09/05/understanding-the-promise-type)
>- [4.C++协程：理解对称转移(Symmetric Transfer)](https://lewissbaker.github.io/2020/05/11/understanding_symmetric_transfer)


    
However, there was one part of these descriptions that may have left you unsatisfied. The all hand-waved over the concept of a “suspend-point” and said something vague like “the coroutine suspends here” and “the coroutine resumes here” but didn’t really go into detail about what that actually means or how it might be implemented by the compiler.  
  
>然而，这些描述中有一个部分可能会让你感到不够满意。它们都对“挂起点（suspend-point）”这一概念一笔带过，只是模糊地说“协程在这里挂起”以及“协程在这里恢复”，却没有真正深入解释这在语义上究竟意味着什么，或者编译器是如何实现这一机制的。  

    
In this post I am going to go a bit deeper to show how all the concepts from the previous posts come together. I’ll show what happens when a coroutine reaches a suspend-point by walking through the lowering of a coroutine into equivalent non-coroutine, imperative C++ code.  
  
>在本文中，我将进一步深入，展示前面几篇文章中的所有概念是如何串联在一起的。我会通过逐步讲解协程被降级（lowering）为`等价的非协程、命令式 C++ 代码`的过程，来说明当协程执行到挂起点（suspend-point）时究竟发生了什么。  

    
Note that I am not going to describe exactly how a particular compiler lowers coroutines into machine code (compilers have extra tricks up their sleeves here), but rather just one possible lowering of coroutines into portable C++ code.  
  
>需要注意的是，我不会精确描述某个具体编译器是如何将协程降级为机器码的（编译器在这方面通常还有一些额外的优化技巧），而是展示一种将协程转换为可移植 C++ 代码的可能实现方式。  

    
Warning: This is going to be a fairly deep dive!  
  
注意：这将是一场相当深入的剖析！  

---

<a id="Setting-the-Scene"></a>
## Setting the Scene

For starters, let’s assume we have a basic `task` type that acts as both an awaitable and a coroutine return-type. For the sake of simplicity, let’s assume that this coroutine type allows producing a result of type `int` asynchronously.  
  
>首先，我们假设存在一个基础的 `task` 类型，它既可以作为 awaitable 使用，也可以作为协程的返回类型。为了简化说明，我们假设这种协程类型能够以异步方式生成一个 `int` 类型的结果。  



In this post we are going to walk through how to lower the following coroutine function into C++ code that does not contain any of the coroutine keywords `co_await`, `co_return` so that we can better understand what this means.  
 
>在本文中，我们将逐步讲解如何将下面这个协程函数降级（lowering）为不包含任何协程关键字（如 `co_await`、`co_return`）的普通 C++ 代码，从而更好地理解这一过程的实际含义。  

**CODE：**

```cpp
// Forward declaration of some other function. Its implementation is not relevant.
task f(int x);

// A simple coroutine that we are going to translate to non-C++ code
task g(int x) {
    int fx = co_await f(x);
    co_return fx * fx;
}
```


---
<a id="Defining-the-task-type"></a>
## Defining the task type  

    
To begin, let us first declare the `task` class that we will be working with.  
 
>首先，我们先声明接下来要使用的 `task` 类。  

    
For the purposes of understanding how the coroutine is lowered, we do not need to know the definitions of the methods for this type. The lowering will just be inserting calls to them.  
 
>为了理解协程是如何被降级的，我们并不需要关心这个类型中各个方法的具体实现。降级过程本质上只是插入对这些方法的调用而已。  

    
The definitions of these methods are not complicated, and I will leave them as an exercise for the reader as practice for understanding the previous posts.  
 
>这些方法的实现并不复杂，我会将其留给读者作为练习，以加深对前面文章内容的理解。  

**CODE:**
```cpp
class task {
public:
    struct awaiter;

    class promise_type {
    public:
        promise_type() noexcept;
        ~promise_type();

        struct final_awaiter {
            bool await_ready() noexcept;
            std::coroutine_handle<> await_suspend(
                std::coroutine_handle<promise_type> h) noexcept;
            void await_resume() noexcept;
        };

        task get_return_object() noexcept;
        std::suspend_always initial_suspend() noexcept;
        final_awaiter final_suspend() noexcept;
        void unhandled_exception() noexcept;
        void return_value(int result) noexcept;

    private:
        friend task::awaiter;
        std::coroutine_handle<> continuation_;
        std::variant<std::monostate, int, std::exception_ptr> result_;
    };

    task(task&& t) noexcept;
    ~task();
    task& operator=(task&& t) noexcept;

    struct awaiter {
        explicit awaiter(std::coroutine_handle<promise_type> h) noexcept;
        bool await_ready() noexcept;
        std::coroutine_handle<promise_type> await_suspend(
            std::coroutine_handle<> h) noexcept;
        int await_resume();
    private:
        std::coroutine_handle<promise_type> coro_;
    };

    awaiter operator co_await() && noexcept;

private:
    explicit task(std::coroutine_handle<promise_type> h) noexcept;

    std::coroutine_handle<promise_type> coro_;
};
```

    
The structure of this task type should be familiar to those that have read the [C++ Coroutines: Understanding Symmetric Transfer](https://lewissbaker.github.io/2020/05/11/understanding_symmetric_transfer) post.  
 
>对于阅读过 [C++ Coroutines: Understanding Symmetric Transfer](https://lewissbaker.github.io/2020/05/11/understanding_symmetric_transfer) 一文的读者来说，这个 `task` 类型的结构应该是比较熟悉的。  

---

<a id="step1"></a>
## Step 1: Determining the promise type

**CODE:**
```cpp
task g(int x) {
    int fx = co_await f(x);
    co_return fx * fx;
}
```

    
When the compiler sees that this function contains one of the three coroutine keywords (`co_await`, `co_yield` or `co_return`) it starts the coroutine transformation process.  
 
>当编译器检测到该函数包含三种协程关键字之一（`co_await`、`co_yield` 或 `co_return`）时，就会启动协程转换（coroutine transformation）过程。  

    
The first step here is determining the `promise_type` to use for this coroutine.  
 
>第一步是确定该协程所使用的 `promise_type`。  

    
This is determined by substituting the return-type and argument-types of the signature as template arguments to the `std::coroutine_traits` type.  
 
>这是通过将函数签名中的返回类型和参数类型作为模板参数传递给 `std::coroutine_traits` 来确定的。  

    
e.g. For our function, `g`, which has return type `task` and a single argument of type `int`, the compiler will look this up using `std::coroutine_traits<task, int>::promise_type`.  
 
>例如，对于我们的函数 `g`，其返回类型为 `task`，并且只有一个类型为 `int` 的参数，编译器会通过 `std::coroutine_traits<task, int>::promise_type` 来查找对应的 `promise_type`。  

    
Let’s define an alias so we can refer to this type later:  
 
>我们定义一个类型别名，以便后续可以引用该类型：  

**CODE:**
```cpp
using __g_promise_t = std::coroutine_traits<task, int>::promise_type;
```

    
* *Note: I am using leading double-underscore here to indicate symbols internal to the compiler that the compiler generates. Such symbols are reserved by the implementation and should not be used in your own code. *  
 
>* *注意：这里使用前导双下划线是为了表示由编译器生成的内部符号。这类符号属于实现保留名称，不应在用户代码中使用。*  

    
Now, as we have not specialised `std::coroutine_traits` this will instantiate the primary template which just defines the nested `promise_type` as an alias of the nested `promise_type` name of the return-type. i.e. this should resolve to the type `task::promise_type` in our case.  
 
>由于我们没有对 `std::coroutine_traits` 进行特化（specialisation），因此会实例化其主模板（primary template）。该主模板会将嵌套的 `promise_type` 定义为返回类型中同名嵌套类型 `promise_type` 的别名。也就是说，在我们的例子中，它最终会解析为 `task::promise_type` 类型。  

---

<a id="step2"></a>
## Step 2: Creating the coroutine state  

    
A coroutine function needs to preserve the state of the coroutine, parameters and local variables when it suspends so that they remain available when the coroutine is later resumed.  
 
>协程函数在挂起时需要保存其状态，包括参数和局部变量，以便在之后恢复执行时这些数据仍然可用。  

   
This state, in C++ standardese, is called the coroutine state and is typically heap allocated.  
 
>在 C++ 标准术语中，这种状态被称为协程状态（coroutine state），通常是在堆上分配的。  

    
Let’s start by defining a struct for the coroutine-state for the coroutine, `g`.  
 
>我们先为协程 `g` 定义一个用于表示协程状态（coroutine state）的结构体。  

    
We don’t know what the contents of this type are going to be yet, so let’s just leave it empty for now.  
 
>目前我们还不知道这个类型具体需要包含哪些成员，因此先将其定义为空结构体即可。  

**CODE:**
```cpp
struct __g_state {
  // to be filled out
};
```

    
The coroutine state contains a number of different things:  
* The promise object  
* Copies of any function parameters  
* Information about the suspend-point that the coroutine is currently suspended at and how to resume/destroy it  
* Storage for any local variables / temporaries whose lifetimes span a suspend-point  
 
>协程状态通常包含以下几部分内容：  
* promise 对象  
* 函数参数的副本  
* 当前协程所处的挂起点（suspend-point）信息，以及如何恢复（resume）或销毁（destroy）协程  
* 用于存储那些生命周期跨越挂起点的局部变量或临时对象  

    
Let’s start by adding storage for the promise object and parameter copies.  
 
>我们先为 promise 对象以及函数参数的副本添加存储空间。  

**CODE:**
```cpp
struct __g_state {
    int x;
    __g_promise_t __promise;

    // to be filled out
};
```

    
Next we should add a constructor to initialise these data-members.  
 
>接下来，我们需要添加一个构造函数来初始化这些数据成员。  

    
Recall that the compiler will first attempt to call the promise constructor with lvalue-references to the parameter copies, if that call is valid, otherwise fall back to calling the default constructor of the promise type.  
 
>回顾一下：编译器会首先尝试使用参数副本的左值引用来调用 `promise` 的构造函数；如果该调用不合法，则会回退（fallback）为调用 `promise` 类型的默认构造函数。  

<!-- TODO ADD linker to why ? -->

    
Let’s create a simple helper to assist with this:  
 
>我们可以创建一个简单的辅助函数来实现这一点：  

**CODE:**
```cpp
template<typename Promise, typename... Params>
Promise construct_promise([[maybe_unused]] Params&... params) {
    if constexpr (std::constructible_from<Promise, Params&...>) {
        return Promise(params...);
    } else {
        return Promise();
    }
}
```

    
Thus the coroutine-state constructor might look something like this:  
 
>因此，这个协程状态（coroutine state）的构造函数可能大致如下所示：  

**CODE:**
```cpp
struct __g_state {
    __g_state(int&& x)
    : x(static_cast<int&&>(x))
    , __promise(construct_promise<__g_promise_t>(this->x))
    {}

    int x;
    __g_promise_t __promise;
    // to be filled out
};
```

    
Now that we have the beginnings of a type to represent the coroutine-state, let’s also start to stub out the beginnings of the lowered implementation of `g()` by having it heap-allocate an instance of the `__g_state` type, passing the function parameters so they can be copied/ moved into the coroutine-state.  
 
>既然我们已经初步构建出了一个用于表示协程状态（coroutine state）的类型，那么接下来也可以开始为 `g()` 的降级实现搭一个基本框架：先在堆上分配一个 `__g_state` 类型的实例，并将函数参数传递给它，以便这些参数能够被复制或移动到协程状态中。  

    
Some terminology - I use the term “ramp function” to refer to the part of the coroutine implementation containing the logic that initialises the coroutine state and gets it ready to start executing the coroutine. i.e. it is like an on-ramp for entering execution of the coroutine body.  
 
>这里补充一个术语说明：我使用“ramp function（入口函数）”来指代协程实现中负责初始化协程状态并使其准备好开始执行的那部分逻辑。也就是说，它相当于进入协程主体执行流程的“入口匝道”。  

**CODE:**
```cpp
task g(int x) {
    auto* state = new __g_state(static_cast<int&&>(x));
    // ... implement rest of the ramp function
}
```

    
Note that our promise-type does not define its own custom `operator new` overloads, and so we are just calling global `::operator new` here.  
 
>需要注意的是，我们的 promise 类型并没有定义自定义的 `operator new` 重载，因此这里实际调用的是全局的 `::operator new`。  

    
If the promise type did define a custom `operator new` then we’d call that instead of the global `::operator new`. We would first check whether `operator new` was callable with the argument list `(size, paramLvalues...)` and if so call it with that argument list. Otherwise, we’d call it with just the `(size)` argument list. The ability for the `operator new` to get access to the parameter list of the coroutine function is sometimes called “parameter preview” and is useful in cases where you want to use an allocator passed as a parameter to allocate storage for the coroutine-state.  
 
>如果 promise 类型定义了自定义的 `operator new`，那么我们会优先调用该版本，而不是全局的 `::operator new`。编译器会首先检查 `operator new` 是否可以使用参数列表 `(size, paramLvalues...)` 进行调用；如果可以，则使用该参数列表进行调用。否则，就只使用 `(size)` 参数列表来调用。  
这种允许 `operator new` 访问协程函数参数列表的能力，通常被称为“参数预览（parameter preview）”。在需要使用通过参数传入的分配器（allocator）来为协程状态分配内存的场景中，这一特性非常有用。  

    
If the compiler found any definition of `__g_promise_t::operator new` then we’d lower to the following logic instead:  
 
>如果编译器检测到 `__g_promise_t::operator new` 存在任意形式的定义，那么降级后的代码将改为类似如下的逻辑：  

**CODE:**
```cpp
template<typename Promise, typename... Args>
void* __promise_allocate(std::size_t size, [[maybe_unused]] Args&... args) {
  if constexpr (requires { Promise::operator new(size, args...); }) {
    return Promise::operator new(size, args...);
  } else {
    return Promise::operator new(size);
  }
}

task g(int x) {
    void* state_mem = __promise_allocate<__g_promise_t>(sizeof(__g_state), x);
    __g_state* state;
    try {
        state = ::new (state_mem) __g_state(static_cast<int&&>(x));
    } catch (...) {
        __g_promise_t::operator delete(state_mem);
        throw;
    }
    // ... implement rest of the ramp function
}
```

    
Also, this promise-type does not define the `get_return_object_on_allocation_failure()` static member function. If this function is defined on the promise-type then the allocation here would instead use the `std::nothrow_t` form of `operator new` and upon returning `nullptr` would then `return __g_promise_t::get_return_object_on_allocation_failure();`.  
 
>另外，这个 promise 类型并没有定义 `get_return_object_on_allocation_failure()` 这个静态成员函数。如果该函数在 promise 类型中被定义，那么这里的内存分配将改为使用 `std::nothrow_t` 版本的 `operator new`；当分配失败并返回 `nullptr` 时，则会执行  
`return __g_promise_t::get_return_object_on_allocation_failure();`。  

    
i.e. it would look something like this instead:  
 
>也就是说，其形式大致会变成如下所示：  

**CODE:**
```cpp
task g(int x) {
    auto* state = ::new (std::nothrow) __g_state(static_cast<int&&>(x));
    if (state == nullptr) {
        return __g_promise_t::get_return_object_on_allocation_failure();
    }
    // ... implement rest of the ramp function
}
```

    
For simplicity for the rest of the example, we’ll just use the simplest form that calls the global `::operator new` memory allocation function.  
 
>为了简化后续示例，我们将采用最简单的形式，即直接调用全局的 `::operator new` 来进行内存分配。  

---
<a id="step3"></a>
## Step 3: Call get_return_object()  

    
The next thing the ramp function does is to call the `get_return_object()` method on the promise object to obtain the return-value of the ramp function.  
 
>接下来，ramp function 会调用 promise 对象上的 `get_return_object()` 方法，以获取该入口函数（ramp function）的返回值。  

    
The return value is stored as a local variable and is returned at the end of the ramp function (after the other steps have been completed).  
 
>该返回值会被存储为一个局部变量，并在 ramp function 的末尾返回（在完成其他步骤之后）。  

**CODE:**
```cpp
task g(int x) {
    auto* state = new __g_state(static_cast<int&&>(x));
    decltype(auto) return_value = state->__promise.get_return_object();
    // ... implement rest of ramp function
    return return_value;
}
```

    
However, now it’s possible that the call to `get_return_object()` might throw, and in which case we want to free the allocated coroutine state. So for good measure, let’s give ownership of the state to a `std::unique_ptr` so that it’s freed in case a subsequent operation throws an exception:  
 
>不过，现在 `get_return_object()` 的调用有可能抛出异常，此时我们需要释放已经分配的协程状态。因此，为了安全起见，可以将该状态的所有权交给 `std::unique_ptr`，这样在后续操作抛出异常时能够自动释放内存：  

**CODE:**
```cpp
task g(int x) {
    std::unique_ptr<__g_state> state(new __g_state(static_cast<int&&>(x)));
    decltype(auto) return_value = state->__promise.get_return_object();
    // ... implement rest of ramp function
    return return_value;
}
```

---
<a id="step4"></a>
## Step 4: The initial-suspend point  

    
The next thing the ramp function does after calling `get_return_object()` is to start executing the body of the coroutine, and the first thing to execute in the body of the coroutine is the initial suspend-point. i.e. we evaluate `co_await promise.initial_suspend()`.  
 
>在调用 `get_return_object()` 之后，ramp function 接下来会开始执行协程函数体，而协程体中首先执行的是初始挂起点（initial suspend-point），也就是对 `co_await promise.initial_suspend()` 进行求值。  

    
Now, ideally we’d just treat the coroutine as initially suspended and then just implement the launching of the coroutine as a resumption of the initially suspended coroutine. However, the specification of the initial-suspend point has a few quirks with regards to how it handles exceptions and the lifetime of the coroutine state. This was a late tweak to the semantics of the initial-suspend point just before C++20 was released to fix some perceived issues here.  
 
>理想情况下，我们可以简单地将协程视为“初始即处于挂起状态”，然后把启动协程的过程实现为对这个初始挂起协程的一次恢复（resume）。然而，初始挂起点（initial suspend-point）的规范在异常处理以及协程状态生命周期方面存在一些细节上的特殊处理。这是 C++20 发布前对初始挂起语义进行的一次较晚期调整，用于修复当时发现的一些问题。  

    
Within the evaluation of the initial-suspend-point, if an exception is thrown either from:  
* the call to `initial_suspend()`,  
* the call to `operator co_await()` on the returned awaitable (if one is defined),  
* the call to `await_ready()` on the awaiter, or  
* the call to `await_suspend()` on the awaiter  
 
>在对初始挂起点（initial suspend-point）进行求值的过程中，如果在以下任一阶段抛出异常：  
* 调用 `initial_suspend()` 时  
* 对返回的 awaitable 调用 `operator co_await()`（如果定义了该操作）时  
* 在 awaiter 上调用 `await_ready()` 时  
* 在 awaiter 上调用 `await_suspend()` 时  


    
Then the exception propagates back to the caller of the ramp function and the coroutine state is automatically destroyed.  
 
>那么该异常会传播回 ramp function 的调用方，同时协程状态（coroutine state）会被自动销毁。  

    
If an exception is thrown either from:  
* the call to `await_resume()`,    
* the destructor of the object returned from `operator co_await()` (if applicable), or    
* the destructor of the object returned from `initial_suspend()`  
 
>如果在以下任一阶段抛出异常：  
* 调用 `await_resume()` 时  
* 销毁由 `operator co_await()` 返回的对象（如果存在）时  
* 销毁由 `initial_suspend()` 返回的对象时  

    
Then this exception is caught by the coroutine body and `promise.unhandled_exception()` is called.  
 
>那么该异常会在协程体内部被捕获，并调用 `promise.unhandled_exception()`。  

    
This means we need to be a bit careful how we handle transforming this part, as some parts will need to live in the ramp function and other parts in the coroutine body.  
 
>这意味着在对这一部分进行转换时需要格外小心，因为有些逻辑需要放在 ramp function 中，而另一些则需要放在协程体内部。  

    
Also, since the objects returned from `initial_suspend()` and (optionally) `operator co_await()` will have lifetimes that span a suspend-point (they are created before the point at which the coroutine suspends and are destroyed after it resumes) the storage for those objects will need to be placed in the coroutine state.  
 
>此外，由 `initial_suspend()` 和（可选的）`operator co_await()` 返回的对象，其生命周期会跨越一个挂起点（它们在协程挂起之前创建，在恢复之后才被销毁），因此这些对象的存储需要放在协程状态（coroutine state）中。  

    
In our particular case, the type returned from `initial_suspend()` is `std::suspend_always`, which happens to be an empty, trivially constructible type. However, logically we still need to store an instance of this type in the coroutine state, so we’ll add storage for it anyway just to show how this works.  
 
>在我们的这个示例中，`initial_suspend()` 返回的类型是 `std::suspend_always`，它是一个[空类型]()且可以进行[平凡构造（trivially constructible）]()。不过，从语义上来说，我们仍然需要在协程状态（coroutine state）中为该类型的实例分配存储空间，因此这里仍然会显式添加对应的成员，以便说明这一机制是如何工作的。  


    
This object will only be constructed at the point that we call `initial_suspend()`, so we need to add a data-member of a certain type that that allows us to explicitly control its lifetime.  
 
>该对象只会在调用 `initial_suspend()` 时才被构造，因此我们需要添加一个特定类型的数据成员，以便能够显式控制它的生命周期。  

    
To support this, let’s first define a helper class, `manual_lifetime` that is trivally constructible and trivially destructible but that lets us explicitly construct/destruct the value stored there when we need to.  
 
>为此，我们先定义一个辅助类 `manual_lifetime`。该类型是[可平凡构造（trivially constructible）]()且[可平凡析构（trivially destructible）]()的，但同时允许我们在需要时显式地构造或析构其中存储的对象。  

**CODE:**
```cpp
template<typename T>
struct manual_lifetime {
    manual_lifetime() noexcept = default;
    ~manual_lifetime() = default;

    // Not copyable/movable
    manual_lifetime(const manual_lifetime&) = delete;
    manual_lifetime(manual_lifetime&&) = delete;
    manual_lifetime& operator=(const manual_lifetime&) = delete;
    manual_lifetime& operator=(manual_lifetime&&) = delete;

    template<typename Factory>
        requires
            std::invocable<Factory&> &&
            std::same_as<std::invoke_result_t<Factory&>, T>
    T& construct_from(Factory factory) noexcept(std::is_nothrow_invocable_v<Factory&>) {
        return *::new (static_cast<void*>(&storage)) T(factory());
    }

    void destroy() noexcept(std::is_nothrow_destructible_v<T>) {
        std::destroy_at(std::launder(reinterpret_cast<T*>(&storage)));
    }

    T& get() & noexcept {
        return *std::launder(reinterpret_cast<T*>(&storage));
    }

private:
    alignas(T) std::byte storage[sizeof(T)];
};
```  

    
Note that the `construct_from()` method is designed to take a lambda here rather than taking the constructor arguments. This allows us to make use of the guaranteed copy-elision when initialising a variable with the result of a function-call to construct the object in-place. If it were instead to take the constructor arguments then we’d end up calling an extra move-constructor unnecessarily.  
 
>需要注意的是，这里的 `construct_from()` 方法被设计为接收一个 lambda，而不是直接接收构造函数参数。这样可以利用函数调用结果初始化变量时的“保证性拷贝消除”（guaranteed copy-elision），从而实现对象的原地构造（in-place construction）。如果改为直接传递构造参数，则会导致额外调用一次不必要的移动构造函数。  

    
Now we can declare a data-member for the temporary returned by `promise.initial_suspend()` using this `manual_lifetime` structure.  
 
>现在，我们可以使用这个 `manual_lifetime` 结构，为 `promise.initial_suspend()` 返回的临时对象声明一个数据成员。  

**CODE:**
```cpp
struct __g_state {
    __g_state(int&& x);

    int x;
    __g_promise_t __promise;
    manual_lifetime<std::suspend_always> __tmp1;
    // to be filled out
};
```

    
The `std::suspend_always` type does not have an `operator co_await()` so we do not need to reserve storage for an extra temporary for the result of that call here.
 
>`std::suspend_always` 类型并没有定义 `operator co_await()`，因此这里不需要为该调用的返回结果额外预留临时对象的存储空间。  

    
Once we’ve constructed this object by calling `intial_suspend()`, we then need to call the trio of methods to implement the `co_await` expression: `await_ready()`, `await_suspend()` and `await_resume()`.
 
>在通过调用 `initial_suspend()` 构造出该对象之后，我们需要依次调用实现 `co_await` 表达式的三个方法：`await_ready()`、`await_suspend()` 和 `await_resume()`。

    
When invoking `await_suspend()` we need to pass it a handle to the current coroutine. For now we can just call `std::coroutine_handle<__g_promise_t>::from_promise()` and pass a reference to that promise. We’ll look at the internals of what this does a little later.
 
>在调用 `await_suspend()` 时，我们需要向其传递一个当前协程的句柄（handle）。暂时我们可以直接调用 `std::coroutine_handle<__g_promise_t>::from_promise()`，并传入该 promise 的引用。关于这一机制的内部实现，我们稍后再进行详细分析。  

    
Also, the result of the call to `.await_suspend(handle)` has type `void` and so we do not need to consider whether to resume this coroutine or another coroutine after calling `await_suspend()` like we do for the `bool` and `coroutine_handle`-returning flavours.  
 
>另外，`.await_suspend(handle)` 的返回类型是 `void`，因此我们不需要像处理返回 `bool` 或 `coroutine_handle` 的情况那样，在调用 `await_suspend()` 之后决定是恢复当前协程还是切换到其他协程。  

    
Finally, as all of the method invocations on the `std::suspend_always` awaiter are declared `noexcept`, we don’t need to worry about exceptions. If they were potentially throwing then we’d need to add extra code to make sure that the temporary `std::suspend_always` object was destroyed before the exception propagated out of the ramp function.  
 
>最后，由于 `std::suspend_always` awaiter 上的所有方法都被声明为 `noexcept`，因此我们无需考虑异常处理问题。如果这些方法可能抛出异常，那么我们就需要额外添加代码，以确保在异常从 ramp function 传播出去之前，临时的 `std::suspend_always` 对象能够被正确销毁。  

    
Once we get to the point where `await_suspend()` has returned successfully or where we are about to start executing the coroutine body we enter the phase where we no longer need to automatically destroy the coroutine-state if an exception is thrown. So we can call `release()` on the `std::unique_ptr` owning the coroutine state to prevent it from being destroyed when we return from the function.  
  
>当执行到 `await_suspend()` 成功返回，或者即将开始执行协程体时，我们就进入了一个新的阶段：此时即使发生异常，也不再需要自动销毁协程状态。因此，我们可以对持有协程状态的 `std::unique_ptr` 调用 `release()`，以防止在函数返回时该状态被自动销毁。  

    
So now we can implement the first part of the initial-suspend expression as follows:  
  
>因此，现在我们可以按如下方式实现初始挂起表达式（initial-suspend expression）的第一部分：  

**CODE:**
```cpp
task g(int x) {
    std::unique_ptr<__g_state> state(new __g_state(static_cast<int&&>(x)));
    decltype(auto) return_value = state->__promise.get_return_object();

    state->__tmp1.construct_from([&]() -> decltype(auto) {
        return state->__promise.initial_suspend();
    });
    if (!state->__tmp1.get().await_ready()) {
        //
        // ... suspend-coroutine here
        //
        state->__tmp1.get().await_suspend(
            std::coroutine_handle<__g_promise_t>::from_promise(state->__promise));

        state.release();

        // fall through to return statement below.
    } else {
        // Coroutine did not suspend.

        state.release();

        //
        // ... start executing the coroutine body
        //
    }
    return __return_val;
}
```

    
The call to `await_resume()` and the destructor of `__tmp1` will appear in the coroutine body and so they do not appear in the ramp function.  
  
>对 `await_resume()` 的调用以及 `__tmp1` 的析构操作将出现在协程体内部，因此它们不会出现在 ramp function 中。  

    
We now have a (mostly) functional evaluation of the initial-suspend point, but we still have a couple of TODO’s in the code for this ramp function. To be able to resolve these we will first need to take a detour to look at the strategy for suspending a coroutine and later resuming it.  
  
>至此，我们已经基本实现了对初始挂起点（initial suspend-point）的求值过程，不过这段 ramp function 的代码里仍然还留有几个待完成项（TODO）。要解决这些问题，我们需要先稍微绕个路，看看协程是如何被挂起的，以及之后又是如何被恢复执行的。  

---
<a id="step5"></a>
## Step 5: Recording the suspend-point   

    
When a coroutine suspends, it needs to make sure it resumes at the same point in the control flow that it suspended at.  
  
>当协程发生挂起时，它需要确保在恢复执行时能够回到之前挂起时的控制流位置。  

    
It also needs to keep track of which objects with automatic-storage duration are alive at each suspend-point so that it knows what needs to be destroyed if the coroutine is destroyed instead of being resumed.  
  
>此外，它还需要跟踪在每个挂起点处哪些具有自动存储期（automatic storage duration）的对象仍然处于存活状态，这样在协程被销毁（而不是恢复执行）时，才能正确地知道需要析构哪些对象。  

    
One way to implement this is to assign each suspend-point in the coroutine a unique number and then store this in an integer data-member of the coroutine state.  
  
>一种实现方式是为协程中的每一个挂起点分配一个唯一编号，并将该编号存储在协程状态中的一个整型数据成员中。  

    
Then whenever a coroutine suspends, it writes the number of the suspend-point at which it is suspending to the coroutine state, and when it is resumed/destroyed we then inspect this integer to see which suspend point it was suspended at.  
  
>当协程发生挂起时，它会将当前挂起点对应的编号写入协程状态中；而在协程被恢复或销毁时，我们再通过检查这个整数值来判断它当时是在哪个挂起点被挂起的。  

    
Note that this is not the only way of storing the suspend-point in the coroutine state, however all 3 major compilers (MSVC, Clang, GCC) use this approach as the time this post was authored (c. 2022). Another potential solution is to use separate resume/destroy function-pointers for each suspend-point, although we will not be exploring this strategy in this post.  
  
>需要注意的是，这并不是在协程状态中存储挂起点的唯一方式，不过在本文撰写时（约 2022 年），三大主流编译器（MSVC、Clang、GCC）都采用了这种方案。另一种可选方案是为每个挂起点分别使用独立的 resume/destroy 函数指针，不过本文不会对这种实现策略进行展开讨论。  

    
So let’s extend our coroutine-state with an integer data-member to store the suspend-point index and initialise it to zero (we’ll always use this as the value for the initial-suspend point).  
  
>因此，我们可以在协程状态中增加一个整型数据成员，用于存储挂起点的索引，并将其初始化为 0（我们约定用该值表示初始挂起点）。  

**CODE:**
```cpp
struct __g_state {
    __g_state(int&& x);

    int x;
    __g_promise_t __promise;
    int __suspend_point = 0;  // <-- add the suspend-point index
    manual_lifetime<std::suspend_always> __tmp1;
    // to be filled out
};
```


---
<a id="step6"></a>
## Step 6: Implementing coroutine_handle::resume() and coroutine_handle::destroy()  

    
When a coroutine is resumed by calling `coroutine_handle::resume()` we need this to end up invoking some function that implements the rest of the body of the suspended coroutine. The invoked body function can then look up the suspend-point index and jump to the appropriate point in the control-flow.  
  
>当通过调用 `coroutine_handle::resume()` 恢复协程时，我们需要使其最终调用某个函数来执行该已挂起协程的剩余主体逻辑。这个被调用的函数随后可以根据挂起点索引查找当前位置，并跳转到对应的控制流位置继续执行。  

    
We also need to implement the `coroutine_handle::destroy()` function so that it invokes the appropriate logic to destroy any in-scope objects at the current suspend-point and we need to implement `coroutine_handle::done()` to query whether the current suspend-point is a final-suspend-point.  
  
>我们还需要实现 `coroutine_handle::destroy()` 函数，以便在当前挂起点调用相应的逻辑来销毁所有处于作用域内的对象；同时还需要实现 `coroutine_handle::done()`，用于判断当前挂起点是否为最终挂起点（final suspend-point）。

    
The interface of the `coroutine_handle` methods does not know about the concrete coroutine state type - the `coroutine_handle<void>` type can point to any coroutine instance. This means we need to implement them in a way that type-erases the coroutine state type.  
  
>`coroutine_handle` 的接口方法并不了解具体的协程状态类型——`coroutine_handle<void>` 可以指向任意协程实例。这意味着我们需要以一种“类型擦除”（type-erasure）的方式来实现这些方法，以屏蔽具体的协程状态类型。  

    
We can do this by storing function-pointers to the resume/destroy functions for that coroutine type and having `coroutine_handle::resume/destroy()` invoke those function-pointers.  
  
>我们可以通过为该协程类型存储指向 resume/destroy 函数的函数指针来实现这一点，并让 `coroutine_handle::resume()` / `destroy()` 调用这些函数指针。  

    
The `coroutine_handle` type also needs to be able to be converted to/from a `void*` using the `coroutine_handle::address()` and `coroutine_handle::from_address()` methods.  
  
>`coroutine_handle` 类型还需要支持通过 `coroutine_handle::address()` 和 `coroutine_handle::from_address()` 方法，在自身与 `void*` 之间进行相互转换。  

    
Furthermore, the coroutine can be resumed/destroyed from any handle to that coroutine - not just the handle that was passed to the most recent `await_suspend()` call.  
  
>此外，协程可以通过指向该协程的任意一个句柄（handle）来进行恢复或销毁，而不仅仅是最近一次传递给 `await_suspend()` 的那个句柄。  

    
These requirements lead us to define the `coroutine_handle` type so that it only contains a pointer to the coroutine-state and that we store the resume/destroy function pointers as data-members of the coroutine state, rather than, say, storing the resume/destroy function pointers in the `coroutine_handle`.  
  
>基于这些需求，我们会将 `coroutine_handle` 设计为仅包含一个指向协程状态（coroutine state）的指针，同时将 resume/destroy 的函数指针存储在协程状态中，而不是存储在 `coroutine_handle` 本身中。  

    
Also, since we need the `coroutine_handle` to be able to point to an arbitrary coroutine-state object we need the layout of the function-pointer data-members to be consistent across all coroutine-state types.  
  
>此外，由于我们需要让 `coroutine_handle` 能够指向任意类型的协程状态对象，因此必须保证这些函数指针数据成员在所有协程状态类型中的内存布局是一致的。  

    
One straight forward way of doing this is having each coroutine-state type inherit from some base-class that contains these data-members.  
  
>一种直接的实现方式是让每个协程状态类型继承自一个包含这些函数指针数据成员的基类。  

    
e.g. We can define the following type as the base-class for all coroutine-state types  
  
>例如，我们可以定义如下类型，作为所有协程状态类型的基类：  

**CODE:**
```cpp
struct __coroutine_state {
    using __resume_fn = void(__coroutine_state*);
    using __destroy_fn = void(__coroutine_state*);

    __resume_fn* __resume;
    __destroy_fn* __destroy;
};
```

    
Then the `coroutine_handle::resume()` method can simply call `__resume()`, passing a pointer to the `__coroutine_state` object. Similarly, we can do this for the `coroutine_handle::destroy()` method and the `__destroy` function-pointer.  
  
>这样，`coroutine_handle::resume()` 方法就可以简单地调用 `__resume()`，并传入指向 `__coroutine_state` 对象的指针。同样地，对于 `coroutine_handle::destroy()` 方法，也可以通过调用对应的 `__destroy` 函数指针来实现。  

    
For the `coroutine_handle::done()` method, we choose to treat a null `__resume` function pointer as an indication that we are at a final-suspend-point. This is convenient since the final suspend point does not support `resume()`, only `destroy()`. If someone tries to call `resume()` on a coroutine suspended at the final-suspend-point (which has undefined-behaviour) then they end up calling a null function pointer which should fail pretty quickly and point out their error.  
  
>对于 `coroutine_handle::done()` 方法，我们可以约定：当 `__resume` 函数指针为空（null）时，表示当前处于最终挂起点（final suspend-point）。这种设计很方便，因为在最终挂起点上不允许调用 `resume()`，只能调用 `destroy()`。如果有人尝试对处于最终挂起点的协程调用 `resume()`（这是未定义行为），那么实际上会调用一个空函数指针，从而很快触发错误，帮助暴露问题。  

    
Given this, we can implement the `coroutine_handle<void>` type as follows:  
  
>基于上述设计，我们可以按如下方式实现 `coroutine_handle<void>` 类型：  

**CODE:**
```cpp
namespace std
{
    template<typename Promise = void>
    class coroutine_handle;

    template<>
    class coroutine_handle<void> {
    public:
        coroutine_handle() noexcept = default;
        coroutine_handle(const coroutine_handle&) noexcept = default;
        coroutine_handle& operator=(const coroutine_handle&) noexcept = default;

        void* address() const {
            return static_cast<void*>(state_);
        }

        static coroutine_handle from_address(void* ptr) {
            coroutine_handle h;
            h.state_ = static_cast<__coroutine_state*>(ptr);
            return h;
        }

        explicit operator bool() noexcept {
            return state_ != nullptr;
        }
        
        friend bool operator==(coroutine_handle a, coroutine_handle b) noexcept {
            return a.state_ == b.state_;
        }

        void resume() const {
            state_->__resume(state_);
        }
        void destroy() const {
            state_->__destroy(state_);
        }

        bool done() const {
            return state_->__resume == nullptr;
        }

    private:
        __coroutine_state* state_ = nullptr;
    };
}
```

---
<a id="step7"></a>
## Step 7: Implementing coroutine_handle<Promise>::promise() and from_promise()  

    
For the more general `coroutine_handle<Promise>` specialisation, most of the implementations can just reuse the `coroutine_handle<void>` implementations. However, we also need to be able to get access to the promise object of the coroutine-state, returned from the `promise()` method, and also construct a `coroutine_handle` from a reference to the promise-object.  
  
>对于更一般化的 `coroutine_handle<Promise>` 特化版本，其大部分实现都可以直接复用 `coroutine_handle<void>` 的实现。不过，我们还需要支持两项额外能力：一是通过 `promise()` 方法访问协程状态中的 promise 对象；二是能够根据 promise 对象的引用构造出对应的 `coroutine_handle`。  

    
However, again we cannot simply point to the concrete coroutine state type since the `coroutine_handle<Promise>` type must be able to refer to any coroutine-state whose promise-type is `Promise`.  
  
>不过，同样地，我们不能简单地直接指向某个具体的协程状态类型，因为 `coroutine_handle<Promise>` 必须能够引用任意一种其 promise 类型为 `Promise` 的协程状态。  

    
We need to define a new coroutine-state base-class that inherits from `__coroutine_state` and which contains the promise object so we can then define all coroutine-state types that use a particular promise-type to inherit from this base-class.  
  
>我们需要定义一个新的协程状态基类，使其继承自 `__coroutine_state`，并在其中包含 promise 对象。这样一来，所有使用某个特定 promise 类型的协程状态类型，就都可以继承自这个基类。  

**CODE:**
```cpp
template<typename Promise>
struct __coroutine_state_with_promise : __coroutine_state {
    __coroutine_state_with_promise() noexcept {}
    ~__coroutine_state_with_promise() {}

    union {
        Promise __promise;
    };
};
```

    
You might be wondering why we declare the `__promise` member inside an anonymous union here…  
  
>你可能会疑惑，为什么这里要把 `__promise` 成员声明在一个匿名联合（anonymous union）里……  

    
The reason for this is that the derived class created for a particular coroutine function contains the definition for the argument-copy data-members. Data members from derived classes are by default initialised after data-members of any base-classes, so declaring the promise object as a normal data-member would mean that the promise object was constructed before the argument-copy data-members.  
  
>这是因为，为某个具体协程函数生成的派生类中会包含用于存储参数副本的数据成员。按照规则，派生类的数据成员会在基类的数据成员之后进行初始化，因此如果将 promise 对象作为普通数据成员声明，就会导致 promise 对象在参数副本数据成员之前被构造。  

    
However, we need the constructor of the promise to be called after the constructor of the argument-copies - references to the argument-copies might need to be passed to the promise constructor.  
  
>然而，我们需要确保 promise 的构造函数在参数副本构造完成之后再被调用——因为在构造 promise 时，可能需要将这些参数副本的引用传递给它。  

    
So we reserve storage for the promise object in this base-class so that it has a consistent offset from the start of the coroutine-state, but leave the derived class responsible for calling the constructor/destructor at the appropriate point after the argument-copies have been initialised. Declaring the `__promise` as a union-member provides this control.  
  
>因此，我们在这个基类中为 promise 对象预留存储空间，以保证它相对于协程状态起始地址具有固定的偏移量，但将其构造和析构的时机交由派生类在参数副本初始化完成之后再进行控制。将 `__promise` 声明为联合（union）成员正是为了实现这种对生命周期的精确控制。  

    
Let’s update the `__g_state` class to now inherit from this new base-class.  
  
>接下来，我们更新 `__g_state` 类，使其继承自这个新的基类。  

**CODE:**
```cpp
struct __g_state : __coroutine_state_with_promise<__g_promise_t> {
    __g_state(int&& __x)
    : x(static_cast<int&&>(__x)) {
        // Use placement-new to initialise the promise object in the base-class
        ::new ((void*)std::addressof(this->__promise))
            __g_promise_t(construct_promise<__g_promise_t>(x));
    }

    ~__g_state() {
        // Also need to manually call the promise destructor before the
        // argument objects are destroyed.
        this->__promise.~__g_promise_t();
    }

    int __suspend_point = 0;
    int x;
    manual_lifetime<std::suspend_always> __tmp1;
    // to be filled out
};
```

    
Now that we have defined the promise-base-class we can now implement the `std::coroutine_handle<Promise>` class template.  
  
>既然我们已经定义好了 promise 基类，现在就可以进一步实现 `std::coroutine_handle<Promise>` 这个类模板了。  

    
Most of the implementation should be largely identical to the equivalent methods in `coroutine_handle<void>` except with a `__coroutine_state_with_promise<Promise>` pointer instead of `__coroutine_state` pointer.  
  
>其大部分实现应当与 `coroutine_handle<void>` 中对应的方法基本一致，区别只在于这里使用的是 `__coroutine_state_with_promise<Promise>*` 指针，而不是 `__coroutine_state*` 指针。  

    
The only new part is the addition of the `promise()` and `from_promise()` functions.  
* The `promise()` method is straight-forward - it just returns a reference to the `__promise` member of the coroutine-state.  
* The `from_promise()` method requires us to calculate the address of the coroutine-state from the address of the promise object. We can do this by just subtracting the offset of the `__promise` member from the address of the promise object.  
  
>唯一新增的部分是引入了 `promise()` 和 `from_promise()` 这两个函数：  
* `promise()` 方法比较直接——它只是返回协程状态中 `__promise` 成员的引用。  
* `from_promise()` 方法则需要我们根据 promise 对象的地址反推出协程状态的地址。实现方式是：从 promise 对象的地址中减去 `__promise` 成员在协程状态中的偏移量（offset）。  

    
Implementation of `coroutine_handle<Promise>`:  
  
>`coroutine_handle<Promise>` 的实现如下：  

**CODE:**
```cpp
namespace std
{
    template<typename Promise>
    class coroutine_handle {
        using state_t = __coroutine_state_with_promise<Promise>;
    public:
        coroutine_handle() noexcept = default;
        coroutine_handle(const coroutine_handle&) noexcept = default;
        coroutine_handle& operator=(const coroutine_handle&) noexcept = default;

        operator coroutine_handle<void>() const noexcept {
            return coroutine_handle<void>::from_address(address());
        }

        explicit operator bool() const noexcept {
            return state_ != nullptr;
        }

        friend bool operator==(coroutine_handle a, coroutine_handle b) noexcept {
            return a.state_ == b.state_;
        }

        void* address() const {
            return static_cast<void*>(static_cast<__coroutine_state*>(state_));
        }

        static coroutine_handle from_address(void* ptr) {
            coroutine_handle h;
            h.state_ = static_cast<state_t*>(static_cast<__coroutine_state*>(ptr));
            return h;
        }

        Promise& promise() const {
            return state_->__promise;
        }

        static coroutine_handle from_promise(Promise& promise) {
            coroutine_handle h;

            // We know the address of the __promise member, so calculate the
            // address of the coroutine-state by subtracting the offset of
            // the __promise field from this address.
            h.state_ = reinterpret_cast<state_t*>(
                reinterpret_cast<unsigned char*>(std::addressof(promise)) -
                offsetof(state_t, __promise));

            return h;
        }

        // Define these in terms of their `coroutine_handle<void>` implementations

        void resume() const {
            static_cast<coroutine_handle<void>>(*this).resume();
        }

        void destroy() const {
            static_cast<coroutine_handle<void>>(*this).destroy();
        }

        bool done() const {
            return static_cast<coroutine_handle<void>>(*this).done();
        }

    private:
        state_t* state_;
    };
}
```

    
Now that we have defined the mechanism by which coroutines are resumed, we can now return to our “ramp” function and update it to initialise the new function-pointer data-members we’ve added to the coroutine-state.  
  
>既然我们已经定义好了协程恢复执行的机制，现在就可以回到前面的 “ramp” 函数，并更新其实现，以初始化我们新增到协程状态中的那些函数指针数据成员。  

---
<a id="step8"></a>
## Step 8: The beginnings of the coroutine body  


    
Let’s now forward-declare resume/destroy functions of the right signature and update the `__g_state` constructor to initialise the coroutine-state so that the resume/destroy function-pointers point at them:  
  
>现在，我们先前置声明签名正确的 resume/destroy 函数，并更新 `__g_state` 的构造函数，以初始化协程状态，使其中的 resume/destroy 函数指针指向这些函数：  

**CODE:**
```cpp
void __g_resume(__coroutine_state* s);
void __g_destroy(__coroutine_state* s);

struct __g_state : __coroutine_state_with_promise<__g_promise_t> {
    __g_state(int&& __x)
    : x(static_cast<int&&>(__x)) {
        // Initialise the function-pointers used by coroutine_handle methods.
        this->__resume = &__g_resume;
        this->__destroy = &__g_destroy;

        // Use placement-new to initialise the promise object in the base-class
        ::new ((void*)std::addressof(this->__promise))
            __g_promise_t(construct_promise<__g_promise_t>(x));
    }

    // ... rest omitted for brevity
};


task g(int x) {
    std::unique_ptr<__g_state> state(new __g_state(static_cast<int&&>(x)));
    decltype(auto) return_value = state->__promise.get_return_object();

    state->__tmp1.construct_from([&]() -> decltype(auto) {
        return state->__promise.initial_suspend();
    });
    if (!state->__tmp1.get().await_ready()) {
        state->__tmp1.get().await_suspend(
            std::coroutine_handle<__g_promise_t>::from_promise(state->__promise));
        state.release();
        // fall through to return statement below.
    } else {
        // Coroutine did not suspend. Start executing the body immediately.
        __g_resume(state.release());
    }
    return return_value;
}
```

    
This now completes the ramp function and we can now focus on the resume/destroy functions for `g()`.  
  
>至此，**ramp 函数**已实现完成，我们现在可以将重点转向 `g()` 的 **resume（恢复执行）** 和 **destroy（销毁）** 函数。  

    
Let’s start by completing the lowering of the initial-suspend expression.  
  
>我们先从完成 **initial_suspend 表达式** 的 **lowering（降级转换）** 开始。  

    
When `__g_resume()` is called and the `__suspend_point` index is 0 then we need it to resume by calling `await_resume()` on `__tmp1` and then calling the destructor of `__tmp1`.  
  
>当调用 `__g_resume()` 且 `__suspend_point` 索引为 0 时，需要通过对 `__tmp1` 调用 `await_resume()` 来恢复执行，然后再调用 `__tmp1` 的析构函数。  

**CODE:**
```cpp
void __g_resume(__coroutine_state* s) {
    // We know that 's' points to a __g_state.
    auto* state = static_cast<__g_state*>(s);

    // Generate a jump-table to jump to the correct place in the code based
    // on the value of the suspend-point index.
    switch (state->__suspend_point) {
    case 0: goto suspend_point_0;
    default: std::unreachable();
    }

suspend_point_0:
    state->__tmp1.get().await_resume();
    state->__tmp1.destroy();

    // TODO: Implement rest of coroutine body.
    //
    //  int fx = co_await f(x);
    //  co_return fx * fx;
}
```

    
And when `__g_destroy()` is called and the `__suspend_point` index is 0 then we need it to just destroy `__tmp1` before then destroying and freeing the coroutine-state.  
  
>当调用 `__g_destroy()` 且 `__suspend_point` 索引为 0 时，它只需要先销毁 `__tmp1`，然后再销毁并释放协程状态。  

**CODE:**
```cpp
void __g_destroy(__coroutine_state* s) {
    auto* state = static_cast<__g_state*>(s);

    switch (state->__suspend_point) {
    case 0: goto suspend_point_0;
    default: std::unreachable();
    }

suspend_point_0:
    state->__tmp1.destroy();
    goto destroy_state;

    // TODO: Add extra logic for other suspend-points here.

destroy_state:
    delete state;
}
```



---
<a id="step9"></a>
## Step 9: Lowering the co_await expression

    
Next, let’s take a look at lowering the `co_await f(x)` expression.  
  
>接下来，我们来看一下如何对 `co_await f(x)` 表达式进行 **lowering（降级转换）**。  

    
First we need to evaluate `f(x)` which returns a temporary `task` object.  
  
>首先，我们需要对 `f(x)` 进行求值，它会返回一个临时的 `task` 对象。  

    
As the temporary `task` is not destroyed until the semicolon at the end of the statement and the statement contains a `co_await` expression, the lifetime of the `task` therefore spans a suspend-point and so it must be stored in the coroutine-state.  
  
>由于该临时 `task` 对象要到语句末尾的分号处才会被销毁，并且该语句包含一个 `co_await` 表达式，因此该 `task` 的生命周期会跨越一个挂起点（suspend-point），所以它必须被存储在协程状态中。  

    
When the `co_await` expression is then evaluated on this temporary `task`, we need to call the `operator co_await()` method which returns a temporary `awaiter` object. The lifetime of this object also spans the suspend-point and so must be stored in the coroutine-state.  
  
>当在这个临时 `task` 上对 `co_await` 表达式进行求值时，我们需要调用 `operator co_await()` 方法，它会返回一个临时的 `awaiter` 对象。该对象的生命周期同样会跨越挂起点（suspend-point），因此也必须存储在协程状态中。  

    
Let’s add the necessary members to the `__g_state` type:  
  
>让我们为 `__g_state` 类型添加必要的成员：  

**CODE:**
```cpp
struct __g_state : __coroutine_state_with_promise<__g_promise_t> {
    __g_state(int&& __x);
    ~__g_state();

    int __suspend_point = 0;
    int x;
    manual_lifetime<std::suspend_always> __tmp1;
    manual_lifetime<task> __tmp2;
    manual_lifetime<task::awaiter> __tmp3;
};
```

    
Then we can update the `__g_resume()` function to initialise these temporaries and then evaluate the 3 `await_ready`, `await_suspend` and `await_resume` calls that comprise the rest of the `co_await` expression.  
  
>然后，我们可以更新 `__g_resume()` 函数，以初始化这些临时对象，并求值构成该 `co_await` 表达式其余部分的 3 个调用：`await_ready`、`await_suspend` 和 `await_resume`。  

    
Note that the `task::awaiter::await_suspend()` method returns a coroutine-handle so we need to generate code that resumes the returned handle.  
  
>注意，`task::awaiter::await_suspend()` 方法返回一个协程句柄（coroutine-handle），因此我们需要生成代码来恢复该返回的句柄。  

    
We also need to update the suspend-point index before calling `await_suspend()` (we’ll use the index 1 for this suspend-point) and then add an extra entry to the jump-table to ensure that we resume back at the right spot.  
  
>我们还需要在调用 `await_suspend()` 之前更新挂起点索引（这个挂起点我们将使用索引 1），并在跳转表（jump-table）中额外添加一个表项，以确保恢复执行时能够回到正确的位置。  

**CODE:**
```cpp
void __g_resume(__coroutine_state* s) {
    // We know that 's' points to a __g_state.
    auto* state = static_cast<__g_state*>(s);

    // Generate a jump-table to jump to the correct place in the code based
    // on the value of the suspend-point index.
    switch (state->__suspend_point) {
    case 0: goto suspend_point_0;
    case 1: goto suspend_point_1; // <-- add new jump-table entry
    default: std::unreachable();
    }

suspend_point_0:
    state->__tmp1.get().await_resume();
    state->__tmp1.destroy();

    //  int fx = co_await f(x);
    state->__tmp2.construct_from([&] {
        return f(state->x);
    });
    state->__tmp3.construct_from([&] {
        return static_cast<task&&>(state->__tmp2.get()).operator co_await();
    });
    if (!state->__tmp3.get().await_ready()) {
        // mark the suspend-point
        state->__suspend_point = 1;

        auto h = state->__tmp3.get().await_suspend(
            std::coroutine_handle<__g_promise_t>::from_promise(state->__promise));
        
        // Resume the returned coroutine-handle before returning.
        h.resume();
        return;
    }

suspend_point_1:
    int fx = state->__tmp3.get().await_resume();
    state->__tmp3.destroy();
    state->__tmp2.destroy();

    // TODO: Implement
    //  co_return fx * fx;
}
```

    
Note that the `int fx` local variable has a lifetime that does not span a suspend-point and so it does not need to be stored in the coroutine-state. We can just store it as a normal local variable in the `__g_resume` function.  
  
>注意，局部变量 `int fx` 的生命周期不会跨越挂起点（suspend-point），因此不需要将其存储在协程状态中。我们只需将它作为 `__g_resume` 函数中的普通局部变量保存即可。  

    
We also need to add the necessary entry to the `__g_destroy()` function to handle when the coroutine is destroyed at this suspend-point.  
  
>我们还需要在 `__g_destroy()` 函数中添加相应的处理分支，以便在协程在该挂起点被销毁时能够正确处理。  

**CODE:**
```cpp
void __g_destroy(__coroutine_state* s) {
    auto* state = static_cast<__g_state*>(s);

    switch (state->__suspend_point) {
    case 0: goto suspend_point_0;
    case 1: goto suspend_point_1; // <-- add new jump-table entry
    default: std::unreachable();
    }

suspend_point_0:
    state->__tmp1.destroy();
    goto destroy_state;

suspend_point_1:
    state->__tmp3.destroy();
    state->__tmp2.destroy();
    goto destroy_state;

    // TODO: Add extra logic for other suspend-points here.

destroy_state:
    delete state;
}
```

    
So now we have finished implementing the statement:  
  
>至此，我们已经完成了该语句的实现：  

**CODE:**
```cpp
int fx = co_await f(x);
```

    
However, the function `f(x)` is not marked `noexcept` and so it can potentially throw an exception. Also, the `awaiter::await_resume()` method is also not marked `noexcept` and can also potentially throw an exception.  
  
>不过，函数 `f(x)` 并未标记为 `noexcept`，因此它有可能抛出异常。此外，`awaiter::await_resume()` 方法同样未标记为 `noexcept`，也可能抛出异常。  

    
When an exception is thrown from a coroutine-body the compiler generates code to catch the exception and then invoke `promise.unhandled_exception()` to give the promise an opportunity to do something with the exception. Let’s look at implementing this aspect next.  
  
>当异常从协程体（coroutine-body）中抛出时，编译器会生成代码来捕获该异常，然后调用 `promise.unhandled_exception()`，以便让 promise 有机会对该异常进行处理。接下来我们就来看这一部分该如何实现。  


---
<a id="step10"></a>
## Step 10: Implementing unhandled_exception()

    
The specification for coroutine definitions [dcl.fct.def.coroutine](https://eel.is/c++draft/dcl.fct.def.coroutine) says that the coroutine behaves as if its function-body were replaced by:  
  
>协程定义的规范 [dcl.fct.def.coroutine](https://eel.is/c++draft/dcl.fct.def.coroutine) 说明，协程的行为就如同其函数体（function-body）被替换为：

**CODE:**
```cpp
{
    promise-type promise promise-constructor-arguments ;
    try {
        co_await promise.initial_suspend() ;
        function-body
    } catch ( ... ) {
        if (!initial-await-resume-called)
            throw ;
        promise.unhandled_exception() ;
    }
final-suspend :
    co_await promise.final_suspend() ;
}
```

    
We have already handled the `initial-await_resume-called` branch separately in the ramp function, so we don’t need to worry about that here.  
  
>我们已经在 **ramp 函数** 中单独处理了 `initial-await_resume-called` 这一分支，因此这里无需再考虑它。  

    
Let’s adjust the `__g_resume()` function to insert the try/catch block around the body.  
  
>让我们调整 `__g_resume()` 函数，在函数体外围插入 `try`/`catch` 块。  

    
Note that we need to be careful to put the `switch` that jumps to the right place inside the try-block as we are not allowed to enter a try-block using a `goto`.  
  
>注意，我们需要谨慎处理，必须将用于跳转到正确位置的 `switch` 语句放在 `try` 块内部，因为不允许使用 `goto` 跳入 `try` 块。  

    
Also, we need to be careful to call `.resume()` on the coroutine handle returned from `await_suspend()` outside of the try/catch block. If an exception is thrown from the call `.resume()` on the returned coroutine then it should not be caught by the current coroutine, but should instead propagate out of the call to `resume()` that resumed this coroutine. So we stash the coroutine-handle in a variable declared at the top of the function and then `goto` a point outside of the try/catch and execute the call to `.resume()` there.  
  
>另外，我们还需要注意，应当在 `try`/`catch` 块之外对 `await_suspend()` 返回的协程句柄调用 `.resume()`。如果对该返回协程调用 `.resume()` 时抛出异常，那么这个异常不应被当前协程捕获，而应当从恢复当前协程的那次 `resume()` 调用向外传播。因此，我们会将该协程句柄暂存到一个在函数开头声明的变量中，然后使用 `goto` 跳转到 `try`/`catch` 块之外的某个位置，并在那里执行对 `.resume()` 的调用。  

**CODE:**
```cpp
void __g_resume(__coroutine_state* s) {
    auto* state = static_cast<__g_state*>(s);

    std::coroutine_handle<void> coro_to_resume;

    try {
        switch (state->__suspend_point) {
        case 0: goto suspend_point_0;
        case 1: goto suspend_point_1; // <-- add new jump-table entry
        default: std::unreachable();
        }

suspend_point_0:
        state->__tmp1.get().await_resume();
        state->__tmp1.destroy();

        //  int fx = co_await f(x);
        state->__tmp2.construct_from([&] {
            return f(state->x);
        });
        state->__tmp3.construct_from([&] {
            return static_cast<task&&>(state->__tmp2.get()).operator co_await();
        });
        
        if (!state->__tmp3.get().await_ready()) {
            state->__suspend_point = 1;
            coro_to_resume = state->__tmp3.get().await_suspend(
                std::coroutine_handle<__g_promise_t>::from_promise(state->__promise));
            goto resume_coro;
        }

suspend_point_1:
        int fx = state->__tmp3.get().await_resume();
        state->__tmp3.destroy();
        state->__tmp2.destroy();

        // TODO: Implement
        //  co_return fx * fx;
    } catch (...) {
        state->__promise.unhandled_exception();
        goto final_suspend;
    }

final_suspend:
    // TODO: Implement
    // co_await promise.final_suspend();

resume_coro:
    coro_to_resume.resume();
    return;
}
```

    
There is a bug in the above code, however. In the case that the `__tmp3.get().await_resume()` call exits with an exception, we would fail to call the destructors of `__tmp3` and `__tmp2` before catching the exception.  
  
>不过，上面的代码存在一个缺陷。在 `__tmp3.get().await_resume()` 调用因异常而退出的情况下，我们会在捕获该异常之前遗漏对 `__tmp3` 和 `__tmp2` 析构函数的调用。  

    
Note that we cannot simply catch the exception, call the destructors and rethrow the exception here as this would change the behaviour of those destructors if they were to call `std::unhandled_exceptions()` since the exception would be “handled”. However if the destructor calls this during exception unwind, then call to `std:::unhandled_exceptions()` should return non-zero.  
  
>注意，我们不能简单地在这里捕获异常、调用析构函数，然后再重新抛出异常，因为如果这些析构函数内部调用了 `std::unhandled_exceptions()`，那么这样做会改变它们的行为：该异常此时会被视为“已处理”。然而，如果析构函数是在异常展开（exception unwind）过程中调用该函数，那么对 `std::unhandled_exceptions()` 的调用应当返回非零值。  

    
We can instead define an RAII helper class to ensure that the destructors get called on scope exit in the case an exception is thrown.  
  
>我们可以改为定义一个 RAII 辅助类，以确保在发生异常时于作用域退出（scope exit）过程中调用这些析构函数。  

**CODE:**
```cpp
template<typename T>
struct destructor_guard {
    explicit destructor_guard(manual_lifetime<T>& obj) noexcept
    : ptr_(std::addressof(obj))
    {}

    // non-movable
    destructor_guard(destructor_guard&&) = delete;
    destructor_guard& operator=(destructor_guard&&) = delete;

    ~destructor_guard() noexcept(std::is_nothrow_destructible_v<T>) {
        if (ptr_ != nullptr) {
            ptr_->destroy();
        }
    }

    void cancel() noexcept { ptr_ = nullptr; }

private:
    manual_lifetime<T>* ptr_;
};

// Partial specialisation for types that don't need their destructors called.
template<typename T>
    requires std::is_trivially_destructible_v<T>
struct destructor_guard<T> {
    explicit destructor_guard(manual_lifetime<T>&) noexcept {}
    void cancel() noexcept {}
};

// Class-template argument deduction to simplify usage
template<typename T>
destructor_guard(manual_lifetime<T>& obj) -> destructor_guard<T>;
```

    
Using this utility, we can now use this type to ensure that variables stored in the coroutine-state are destroyed when an exception is thrown.  
  
>借助这个工具，我们现在可以使用该类型来确保当异常被抛出时，存储在协程状态中的变量能够被正确销毁。  

    
Let’s also use this class to call the destructors of the existing varibles so that it also calls their destructors when they naturally go out of scope.  
  
>我们还可以使用这个类来管理已有变量的析构调用，这样在它们正常离开作用域时也会自动调用其析构函数。  

**CODE:**
```cpp
void __g_resume(__coroutine_state* s) {
    auto* state = static_cast<__g_state*>(s);

    std::coroutine_handle<void> coro_to_resume;

    try {
        switch (state->__suspend_point) {
        case 0: goto suspend_point_0;
        case 1: goto suspend_point_1; // <-- add new jump-table entry
        default: std::unreachable();
        }

suspend_point_0:
        {
            destructor_guard tmp1_dtor{state->__tmp1};
            state->__tmp1.get().await_resume();
        }

        //  int fx = co_await f(x);
        {
            state->__tmp2.construct_from([&] {
                return f(state->x);
            });
            destructor_guard tmp2_dtor{state->__tmp2};

            state->__tmp3.construct_from([&] {
                return static_cast<task&&>(state->__tmp2.get()).operator co_await();
            });
            destructor_guard tmp3_dtor{state->__tmp3};

            if (!state->__tmp3.get().await_ready()) {
                state->__suspend_point = 1;

                coro_to_resume = state->__tmp3.get().await_suspend(
                    std::coroutine_handle<__g_promise_t>::from_promise(state->__promise));

                // A coroutine suspends without exiting scopes.
                // So cancel the destructor-guards.
                tmp3_dtor.cancel();
                tmp2_dtor.cancel();

                goto resume_coro;
            }

            // Don't exit the scope here.
            //
            // We can't 'goto' a label that enters the scope of a variable with a
            // non-trivial destructor. So we have to exit the scope of the destructor
            // guards here without calling the destructors and then recreate them after
            // the `suspend_point_1` label.
            tmp3_dtor.cancel();
            tmp2_dtor.cancel();
        }

suspend_point_1:
        int fx = [&]() -> decltype(auto) {
            destructor_guard tmp2_dtor{state->__tmp2};
            destructor_guard tmp3_dtor{state->__tmp3};
            return state->__tmp3.get().await_resume();
        }();

        // TODO: Implement
        //  co_return fx * fx;
    } catch (...) {
        state->__promise.unhandled_exception();
        goto final_suspend;
    }

final_suspend:
    // TODO: Implement
    // co_await promise.final_suspend();

resume_coro:
    coro_to_resume.resume();
    return;
}
```

    
Now our coroutine body will now destroy local variables correctly in the presence of any exceptions and will correctly call `promise.unhandled_exception()` if those exceptions propagate out of the coroutine body.  
  
>现在，我们的协程体在存在异常的情况下也能够正确销毁局部变量，并且当这些异常从协程体传播出去时，也会正确调用 `promise.unhandled_exception()`。

    
It’s worth noting here that there can also be special handling needed for the case where the `promise.unhandled_exception()` method itself exits with an exception (e.g. if it rethrows the current exception).  
  
>这里还需要注意一种特殊情况：如果 `promise.unhandled_exception()` 方法本身在执行过程中抛出异常（例如重新抛出当前异常），则可能需要额外的处理。

    
In this case, the coroutine would need to catch the exception, mark the coroutine as suspended at a final-suspend-point, and then rethrow the exception.  
  
>在这种情况下，协程需要捕获该异常，将协程标记为在最终挂起点（final-suspend-point）处挂起，然后再重新抛出该异常。  

    
For example: The `__g_resume()` function’s catch-block would need to look like this:  
  
>例如：`__g_resume()` 函数中的 `catch` 块需要类似如下形式：  

**CODE:**
```cpp
try {
  // ...
} catch (...) {
    try {
        state->__promise.unhandled_exception();
    } catch (...) {
        state->__suspend_point = 2;
        state->__resume = nullptr; // mark as final-suspend-point
        throw;
    }
}
```

    
and we’d need to add an extra entry to the `__g_destroy` function’s jump table:  
  
>并且我们还需要在 `__g_destroy` 函数的跳转表中额外添加一个表项：  

**CODE:**
```cpp
switch (state->__suspend_point) {
case 0: goto suspend_point_0;
case 1: goto suspend_point_1;
case 2: goto destroy_state; // no variables in scope that need to be destroyed
                            // just destroy the coroutine-state object.
}
```

    
Note that in this case, the final-suspend-point is not necessarily the same suspend-point as the final-suspend-point as the `co_await promise.final_suspend()` suspend-point.  
  
>注意，在这种情况下，这个最终挂起点（final-suspend-point）不一定与 `co_await promise.final_suspend()` 所对应的最终挂起点是同一个挂起点。  

    
This is because the `promise.final_suspend()` suspend-point will often have some extra temporary objects related to the `co_await` expression which need to be destroyed when `coroutine_handle::destroy()` is called. Whereas, if promise.`unhandled_exception()` exits with an exception then those temporary objects will not exist and so won’t need to be destroyed by `coroutine_handle::destroy()`.  
  
>这是因为，`promise.final_suspend()` 所对应的挂起点通常还会包含一些与该 `co_await` 表达式相关的额外临时对象，而这些对象在调用 `coroutine_handle::destroy()` 时需要被销毁。相较之下，如果 `promise.unhandled_exception()` 以异常方式退出，那么这些临时对象并不存在，因此 `coroutine_handle::destroy()` 也就无需销毁它们。  


---
<a id="step11"></a>
## Step 11: Implementing co_return  

    
The next step is to implement the `co_return fx * fx;` statement.  
  
>下一步是实现 `co_return fx * fx;` 语句。  

    
This is relatively straight-forward compared to some of the previous steps.  
  
>与前面的一些步骤相比，这一步相对比较直接。  

    
The `co_return <expr>` statement gets mapped to:  
  
>`co_return <expr>` 语句会被转换为：  

**CODE:**
```cpp
promise.return_value(<expr>);
goto final-suspend-point;
```

    
So we can simply replace the TODO comment with:  
  
>因此，我们可以直接用以下内容替换该 TODO 注释：  

**CODE:**
```cpp
state->__promise.return_value(fx * fx);
goto final_suspend;
```
 
Easy.  

---
<a id="step12"></a>
## Step 12: Implementing final_suspend()  

    
The final TODO in the code is now to implement the `co_await promise.final_suspend()` statement.  
  
>代码中的最后一个 TODO 是实现 `co_await promise.final_suspend()` 语句。  

    
The `final_suspend()` method returns a temporary `task::promise_type::final_awaiter` type, which will need to be stored in the coroutine-state and destroyed in `__g_destroy`.  
  
>`final_suspend()` 方法返回一个临时的 `task::promise_type::final_awaiter` 类型对象，该对象需要被存储在协程状态中，并在 `__g_destroy` 中被销毁。  

    
This type does not have its own `operator co_await()`, so we don’t need an additional temporary object for the result of that call.  
  
>该类型没有定义自身的 `operator co_await()`，因此我们不需要为该调用结果额外创建一个临时对象。  

    
Like the `task::awaiter` type, this also uses the coroutine-handle-returning form of `await_suspend()`. So we need to ensure that we call `resume()` on the returned handle.  
  
>与 `task::awaiter` 类型类似，它同样使用返回协程句柄（coroutine-handle）的 `await_suspend()` 形式。因此，我们需要确保对返回的句柄调用 `resume()`。  

    
If the coroutine does not suspend at the final-suspend-point then the coroutine-state is implicitly destroyed. So we need to delete the state object if execution reaches the end of the coroutine.  
  
>如果协程在最终挂起点（final-suspend-point）没有发生挂起，那么协程状态会被隐式销毁。因此，如果执行流程到达协程末尾，我们需要显式删除该状态对象。  

    
Also, as all of the final-suspend logic is required to be noexcept, we don’t need to worry about exceptions being thrown from any of the sub-expressions here.  
  
>另外，由于所有与 final-suspend 相关的逻辑都要求为 `noexcept`，因此我们无需担心这里的任何子表达式会抛出异常。  

    
Let’s first add the data-member to the `__g_state` type.  
  
>我们先为 `__g_state` 类型添加相应的数据成员。  

**CODE:**
```cpp
struct __g_state : __coroutine_state_with_promise<__g_promise_t> {
    __g_state(int&& __x);
    ~__g_state();

    int __suspend_point = 0;
    int x;
    manual_lifetime<std::suspend_always> __tmp1;
    manual_lifetime<task> __tmp2;
    manual_lifetime<task::awaiter> __tmp3;
    manual_lifetime<task::promise_type::final_awaiter> __tmp4; // <---
};
```
    
Then we can implement the body of the final-suspend expression as follows:  
  
>然后，我们可以按如下方式实现 final-suspend 表达式的主体：  

**CODE:**
```cpp
final_suspend:
    // co_await promise.final_suspend
    {
        state->__tmp4.construct_from([&]() noexcept {
            return state->__promise.final_suspend();
        });
        destructor_guard tmp4_dtor{state->__tmp4};

        if (!state->__tmp4.get().await_ready()) {
            state->__suspend_point = 2;
            state->__resume = nullptr; // mark as final suspend-point

            coro_to_resume = state->__tmp4.get().await_suspend(
                std::coroutine_handle<__g_promise_t>::from_promise(state->__promise));

            tmp4_dtor.cancel();
            goto resume_coro;
        }

        state->__tmp4.get().await_resume();
    }

    //  Destroy coroutine-state if execution flows off end of coroutine
    delete state;
    return;
```

    
And now we also need to update the `__g_destroy` function to handle this new suspend-point.  
  
>现在，我们还需要更新 `__g_destroy` 函数，以处理这个新的挂起点。  

**CODE:**
```cpp
void __g_destroy(__coroutine_state* state) {
    auto* state = static_cast<__g_state*>(s);

    switch (state->__suspend_point) {
    case 0: goto suspend_point_0;
    case 1: goto suspend_point_1;
    case 2: goto suspend_point_2;
    default: std::unreachable();
    }

suspend_point_0:
    state->__tmp1.destroy();
    goto destroy_state;

suspend_point_1:
    state->__tmp3.destroy();
    state->__tmp2.destroy();
    goto destroy_state;

suspend_point_2:
    state->__tmp4.destroy();
    goto destroy_state;

destroy_state:
    delete state;
}
```

    
We now have a fully functional lowering of the `g()` coroutine function.  
  
>至此，我们已经完成了对 `g()` 协程函数的完整 lowering（降级转换）实现。  

We’re done! That’s it!  
Or is it….  




---
<a id="step13"></a>
## Step 13: Implementing symmetric-transfer and the noop-coroutine  

    
It turns out there is actually a problem with the way we have implemented our `__g_resume()` function above.  
  
>事实证明，我们上面实现的 `__g_resume()` 函数实际上存在一个问题。  

    
The problems with this were discussed in more detail in the previous blog post so if you want to understand the problem more deeply please take a look at the post [C++ Coroutines: Understanding Symmetric Transfer](https://lewissbaker.github.io/2020/05/11/understanding_symmetric_transfer).  
  
>关于这个问题的更详细讨论可以参考上一篇博客文章。如果你希望更深入地理解该问题，请查看：[C++ Coroutines: Understanding Symmetric Transfer](https://lewissbaker.github.io/2020/05/11/understanding_symmetric_transfer)。  

    
The specification for [expr.await](https://eel.is/c++draft/expr.await) gives a little hint about how we should be handling the coroutine-handle-returning flavour of `await_suspend`: 

- If the type of await-suspend is `std​::​coroutine_­handle<Z>`, await-suspend`.resume()` is evaluated.  
- [Note 1: This resumes the coroutine referred to by the result of await-suspend. Any number of coroutines can be successively resumed in this fashion, eventually returning control flow to the current coroutine caller or resumer ([dcl.fct.def.coroutine](https://eel.is/c++draft/dcl.fct.def.coroutine)). —- end note]  
  
>[expr.await](https://eel.is/c++draft/expr.await) 的规范对我们应如何处理返回协程句柄（coroutine-handle）的 `await_suspend` 形式提供了一些提示：

- 如果 `await_suspend` 的类型为 `std::coroutine_handle<Z>`，则会对 `await_suspend().resume()` 进行求值。  
- [注 1：这会恢复由 `await_suspend` 返回结果所引用的协程。可以通过这种方式连续恢复任意数量的协程，最终将控制流返回到当前协程的调用者或恢复者（[dcl.fct.def.coroutine](https://eel.is/c++draft/dcl.fct.def.coroutine)）。——注释结束]

    
The note there, while non-normative and thus non-binding, is strongly encouraging compilers to implement this in such a way that it performs a tail-call to resume the next coroutine rather than resuming the next coroutine recursively. This is because resuming the next coroutine recursively can easily lead to unbounded stack growth if coroutines resume each other in a loop.  
  
>该注释虽然是非规范性的（non-normative），因此不具有约束力，但它强烈建议编译器以尾调用（tail-call）的方式来恢复下一个协程，而不是以递归方式恢复下一个协程。这是因为，如果协程在循环中相互恢复，递归地恢复下一个协程很容易导致栈空间无限增长。  

    
The problem is that we are calling `.resume()` on the next coroutine from within the body of the `__g_resume()` function and then returning, so the stack space used by the `__g_resume()` frame is not freed until after the next coroutine suspends and returns.  
  
>问题在于，我们是在 `__g_resume()` 函数体内部对下一个协程调用 `.resume()`，然后才返回，因此，`__g_resume()` 栈帧所占用的栈空间要等到下一个协程挂起并返回之后才会被释放。  

    
Compilers are able to do this by implementing the resumption of the next coroutine as a tail-call. In this way, the compiler generates code that first pops the the current stack frame, preserving the return-address, and then executes a `jmp` to the next coroutine’s resume-function.  
  
>编译器可以通过将对下一个协程的恢复实现为尾调用（tail-call）来做到这一点。这样一来，编译器生成的代码会先弹出当前栈帧，同时保留返回地址，然后再执行一条跳转到下一个协程恢复函数的 `jmp` 指令。  

    
As we don’t have a mechanism in C++ to specify that a function-call in the tail-position should be a tail-call we will need to instead actually return from the resume-function so that its stack-space can be freed, and then have the caller resume the next coroutine.  
  
>由于 C++ 并没有提供一种机制来指定处于尾位置（tail-position）的函数调用应当被实现为尾调用（tail-call），因此我们需要改为真正从恢复函数（resume-function）返回，以便释放其所占用的栈空间，然后再由调用方去恢复下一个协程。  

    
As the next coroutine may also need to resume another coroutine when it suspends, and this may happen indefinitely, the caller will need to resume the coroutines in a loop.  
  
>由于下一个协程在其挂起时也可能需要恢复另一个协程，而且这种情况可能会无限持续下去，因此调用方需要在一个循环中持续恢复这些协程。  

    
Such a loop is typically called a “trampoline loop” as we return back to the loop from one coroutine and then “bounce” off the loop back into the next coroutine.  
  
>这种循环通常被称为“trampoline loop（蹦床循环）”，因为我们会从一个协程返回到该循环，然后再从循环“反弹”进入下一个协程。  

    
If we modify the signature of the resume-function to return a pointer to the next coroutine’s coroutine-state instead of returning void, then the `coroutine_handle::resume()` function can then just immediately call the `__resume()` function-pointer for the next coroutine to resume it.  
  
>如果我们将恢复函数（resume-function）的签名修改为返回指向下一个协程协程状态（coroutine-state）的指针，而不是返回 `void`，那么 `coroutine_handle::resume()` 函数就可以直接调用下一个协程的 `__resume()` 函数指针来恢复它。  

    
Let’s change the signature of the __resume_fn for a `__coroutine_state`:  
  
>让我们修改 `__coroutine_state` 的 `__resume_fn` 的签名：  

**CODE:**
```cpp
struct __coroutine_state {
    using __resume_fn = __coroutine_state* (__coroutine_state*);
    using __destroy_fn = void (__coroutine_state*);

    __resume_fn* __resume;
    __destroy_fn* __destroy;
};
```

    
Then we can write the `coroutine_handle::resume()` function something like this:  
  
>然后，我们就可以将 `coroutine_handle::resume()` 函数写成类似下面这样：  

**CODE:**
```cpp
void std::coroutine_handle<void>::resume() const {
    __coroutine_state* s = state_;
    do {
        s = s->__resume(s);
    } while (/* some condition */);
}
```

    
The next question then becomes: “What should the condition be?”  
  
>接下来的问题就是：“循环条件应该是什么？”  

    
This is where the `std::noop_coroutine()` helper comes into the picture.  
  
>这时，`std::noop_coroutine()` 这个辅助工具就派上用场了。  

    
The `std::noop_coroutine()` is a factory function that returns a special coroutine handle that has a no-op `resume()` and `destroy()` method. If a coroutine suspends and returns the noop-coroutine-handle from the `await_suspend()` method then this indicates that there is no more coroutine to resume and that the invocation of `coroutien_handle::resume()` that resumed this coroutine should return to its caller.  
  
>`std::noop_coroutine()` 是一个工厂函数，用于返回一个特殊的协程句柄，其 `resume()` 和 `destroy()` 方法都不执行任何操作（no-op）。如果某个协程在挂起时从 `await_suspend()` 方法返回这个 noop coroutine handle，就表示已经没有更多协程需要恢复执行，此时，恢复当前协程的那次 `coroutine_handle::resume()` 调用应当直接向其调用方返回。  

    
So we need to implement `std::noop_coroutine()` and the condition in `coroutine_handle::resume()` so that the condition returns false and the loop exits when the `__coroutine_state` pointer points to the noop-coroutine-state.  
  
>因此，我们需要实现 `std::noop_coroutine()`，以及 `coroutine_handle::resume()` 中的循环条件，使得当 `__coroutine_state` 指针指向 noop coroutine state 时，该条件返回 `false`，从而退出循环。  

    
One strategy we can use here is to define a static instance of `__coroutine_state` that is designated as the noop-coroutine-state. The `std::noop_coroutine()` function can return a coroutine-handle that points to this object, and we can compare the `__coroutine_state` pointer to the address of that object to see if a particular coroutine handle is the noop-coroutine.  
 
>这里可以采用的一种策略是：定义一个静态的 `__coroutine_state` 实例，并将其指定为 noop coroutine state。`std::noop_coroutine()` 函数可以返回一个指向该对象的协程句柄，而我们则可以将某个 `__coroutine_state` 指针与该对象的地址进行比较，以判断相应的协程句柄是否为 noop coroutine。   

    
First let’s define this special noop-coroutine-state object:  
  
>首先，我们来定义这个特殊的 noop coroutine state 对象：  

**CODE:**
```cpp
struct __coroutine_state {
    using __resume_fn = __coroutine_state* (__coroutine_state*);
    using __destroy_fn = void (__coroutine_state*);

    __resume_fn* __resume;
    __destroy_fn* __destroy;

    static __coroutine_state* __noop_resume(__coroutine_state* state) noexcept {
        return state;
    }

    static void __noop_destroy(__coroutine_state*) noexcept {}

    static const __coroutine_state __noop_coroutine;
};

inline const __coroutine_state __coroutine_state::__noop_coroutine{
    &__coroutine_state::__noop_resume,
    &__coroutine_state::__noop_destroy
};
```

    
Then we can implement the `std::coroutine_handle<noop_coroutine_promise>` specialisation.  
  
>然后，我们就可以实现 `std::coroutine_handle<noop_coroutine_promise>` 的特化版本。  

**CODE:**
```cpp
namespace std
{
    struct noop_coroutine_promise {};

    using noop_coroutine_handle = coroutine_handle<noop_coroutine_promise>;

    noop_coroutine_handle noop_coroutine() noexcept;

    template<>
    class coroutine_handle<noop_coroutine_promise> {
    public:
        constexpr coroutine_handle(const coroutine_handle&) noexcept = default;
        constexpr coroutine_handle& operator=(const coroutine_handle&) noexcept = default;

        constexpr explicit operator bool() noexcept { return true; }

        constexpr friend bool operator==(coroutine_handle, coroutine_handle) noexcept {
            return true;
        }

        operator coroutine_handle<void>() const noexcept {
            return coroutine_handle<void>::from_address(address());
        }

        noop_coroutine_promise& promise() const noexcept {
            static noop_coroutine_promise promise;
            return promise;
        }

        constexpr void resume() const noexcept {}
        constexpr void destroy() const noexcept {}
        constexpr bool done() const noexcept { return false; }

        constexpr void* address() const noexcept {
            return const_cast<__coroutine_state*>(&__coroutine_state::__noop_coroutine);
        }
    private:
        constexpr coroutine_handle() noexcept = default;

        friend noop_coroutine_handle noop_coroutine() noexcept {
            return {};
        }
    };
}
```

    
And we can update `coroutine_handle::resume()` to exit when the noop-coroutine-state is returned.  
  
>并且我们可以更新 `coroutine_handle::resume()`，使其在返回 noop coroutine state 时退出。  

**CODE:**
```cpp
void std::coroutine_handle<void>::resume() const {
    __coroutine_state* s = state_;
    do {
        s = s->__resume(s);
    } while (s != &__coroutine_state::__noop_coroutine);
}
```

    
And finally, we can update our `__g_resume()` function to now return the `__coroutine_state*`.  
  
>最后，我们可以更新 `__g_resume()` 函数，使其现在返回 `__coroutine_state*`。  

    
This just involves updating the signature and replacing:  
  
>这只需要更新函数签名，并替换如下内容：  

**CODE:**
```cpp
coro_to_resume = ...;
goto resume_coro;
```

with  

**CODE:**
```cpp
auto h = ...;
return static_cast<__coroutine_state*>(h.address());
```

    
and then at the very end of the function (after the `delete state;` statement) adding  
  
>然后在函数末尾（`delete state;` 语句之后）添加：  

**CODE:**
```cpp
return static_cast<__coroutine_state*>(std::noop_coroutine().address());
```  

---
<a id="One-last-thing"></a>
## One last thing

    
Those with a keen eye may have noticed that the coroutine-state type `__g_state` is actually larger than it needs to be.  
  
>细心的读者可能已经注意到，协程状态类型 `__g_state` 实际上比其所需的大小更大。  

    
The data-members for the 4 temporary values each reserve storage for their respective values. However, the lifetimes of some of the temporary values do not overlap and so in theory we can save space in the coroutine-state by reusing the storage of an object for the next object after its lifetime has ended.  
  
>这 4 个临时值的数据成员各自为其对应的值分配了存储空间。然而，其中一些临时对象的生命周期并不重叠，因此从理论上讲，我们可以在一个对象生命周期结束后复用其存储空间来存放下一个对象，从而减少协程状态的占用空间。  

    
To be able to take advantage of this we can instead define the data-members in an anonymous union where appropriate.  
  
>为了利用这一点，我们可以在适当的情况下将这些数据成员定义在一个匿名联合（anonymous union）中。  

    
Looking at the lifetimes of the temporary varaibles we have:  
- `__tmp1` - exists only within co_await `promise.initial_suspend();` statement  
- `__tmp2` - exists only within int fx = `co_await f(x);` statement  
- `__tmp3` - exists only within int fx = `co_await f(x);` statement - nested inside lifetime of `__tmp2`  
- `__tmp4` - exists only within `co_await promise.final_suspend();` statement  
  
>根据这些临时变量的生命周期分析如下：

- `__tmp1` —— 仅存在于 `co_await promise.initial_suspend();` 语句中  
- `__tmp2` —— 仅存在于 `int fx = co_await f(x);` 语句中  
- `__tmp3` —— 仅存在于 `int fx = co_await f(x);` 语句中 —— 且其生命周期嵌套在 `__tmp2` 之内  
- `__tmp4` —— 仅存在于 `co_await promise.final_suspend();` 语句中    

    
Since lifetimes of `__tmp2` and `__tmp3` overlap we must place them in a struct together as they both need to exist at the same time.  
  
>由于 `__tmp2` 和 `__tmp3` 的生命周期存在重叠，因此必须将它们放在同一个结构体（struct）中，因为它们需要同时存在。  

    
However, the `__tmp1` and `__tmp4` members do not have lifetimes that overlap and so they can be placed together in an anonymous `union`.  
  
>不过，`__tmp1` 和 `__tmp4` 这两个成员的生命周期并不重叠，因此可以将它们放在同一个匿名 `union` 中。  

    
Thus we can change our data-member definition to:  
  
>因此，我们可以将数据成员的定义修改为：  

**CODE:**
```cpp
struct __g_state : __coroutine_state_with_promise<__g_promise_t> {
    __g_state(int&& x);
    ~__g_state();

    int __suspend_point = 0;
    int x;

    struct __scope1 {
        manual_lifetime<task> __tmp2;
        manual_lifetime<task::awaiter> __tmp3;
    };

    union {
        manual_lifetime<std::suspend_always> __tmp1;
        __scope1 __s1;
        manual_lifetime<task::promise_type::final_awaiter> __tmp4;
    };
};
```

    
Then, because the `__tmp2` and `__tmp3` variables are now nested inside the `__s1` object, we need to update references to them to now be e.g. `state->__s1.tmp2`. But otherwise the rest of the code stays the same.  
  
>然后，由于 `__tmp2` 和 `__tmp3` 变量现在被嵌套在 `__s1` 对象中，我们需要将对它们的引用更新为例如 `state->__s1.tmp2`。除此之外，其余代码保持不变。  

    
This should save an additional 16 bytes of the coroutine-state size as we no longer need extra storage + padding for the `__tmp1` and `__tmp4` data-members - which would otherwise be padded to the size of a pointer, despite being empty types.  
  
>这样可以额外节省 16 字节的协程状态（coroutine-state）空间，因为我们不再需要为 `__tmp1` 和 `__tmp4` 这两个数据成员提供额外的存储和填充（padding）——否则即使它们是空类型，也通常会被填充到指针大小。  


---
<a id="Tying-it-all-together"></a>
## Tying it all together

Ok, so the final code we have generated for the coroutine function:  
  
>好的，那么我们为该协程函数最终生成的代码如下：  

**CODE:**
```cpp
task g(int x) {
    int fx = co_await f(x);
    co_return fx * fx;
}
```

is the following:

**CODE:**
```cpp
/////
// The coroutine promise-type

using __g_promise_t = std::coroutine_traits<task, int>::promise_type;

__coroutine_state* __g_resume(__coroutine_state* s);
void __g_destroy(__coroutine_state* s);

/////
// The coroutine-state definition

struct __g_state : __coroutine_state_with_promise<__g_promise_t> {
    __g_state(int&& x)
    : x(static_cast<int&&>(x)) {
        // Initialise the function-pointers used by coroutine_handle methods.
        this->__resume = &__g_resume;
        this->__destroy = &__g_destroy;

        // Use placement-new to initialise the promise object in the base-class
        // after we've initialised the argument copies.
        ::new ((void*)std::addressof(this->__promise))
            __g_promise_t(construct_promise<__g_promise_t>(this->x));
    }

    ~__g_state() {
        this->__promise.~__g_promise_t();
    }

    int __suspend_point = 0;

    // Argument copies
    int x;

    // Local variables/temporaries
    struct __scope1 {
        manual_lifetime<task> __tmp2;
        manual_lifetime<task::awaiter> __tmp3;
    };

    union {
        manual_lifetime<std::suspend_always> __tmp1;
        __scope1 __s1;
        manual_lifetime<task::promise_type::final_awaiter> __tmp4;
    };
};

/////
// The "ramp" function

task g(int x) {
    std::unique_ptr<__g_state> state(new __g_state(static_cast<int&&>(x)));
    decltype(auto) return_value = state->__promise.get_return_object();

    state->__tmp1.construct_from([&]() -> decltype(auto) {
        return state->__promise.initial_suspend();
    });
    if (!state->__tmp1.get().await_ready()) {
        state->__tmp1.get().await_suspend(
            std::coroutine_handle<__g_promise_t>::from_promise(state->__promise));
        state.release();
        // fall through to return statement below.
    } else {
        // Coroutine did not suspend. Start executing the body immediately.
        __g_resume(state.release());
    }
    return return_value;
}

/////
//  The "resume" function

__coroutine_state* __g_resume(__coroutine_state* s) {
    auto* state = static_cast<__g_state*>(s);

    try {
        switch (state->__suspend_point) {
        case 0: goto suspend_point_0;
        case 1: goto suspend_point_1; // <-- add new jump-table entry
        default: std::unreachable();
        }

suspend_point_0:
        {
            destructor_guard tmp1_dtor{state->__tmp1};
            state->__tmp1.get().await_resume();
        }

        //  int fx = co_await f(x);
        {
            state->__s1.__tmp2.construct_from([&] {
                return f(state->x);
            });
            destructor_guard tmp2_dtor{state->__s1.__tmp2};

            state->__s1.__tmp3.construct_from([&] {
                return static_cast<task&&>(state->__s1.__tmp2.get()).operator co_await();
            });
            destructor_guard tmp3_dtor{state->__s1.__tmp3};

            if (!state->__s1.__tmp3.get().await_ready()) {
                state->__suspend_point = 1;

                auto h = state->__s1.__tmp3.get().await_suspend(
                    std::coroutine_handle<__g_promise_t>::from_promise(state->__promise));

                // A coroutine suspends without exiting scopes.
                // So cancel the destructor-guards.
                tmp3_dtor.cancel();
                tmp2_dtor.cancel();

                return static_cast<__coroutine_state*>(h.address());
            }

            // Don't exit the scope here.
            // We can't 'goto' a label that enters the scope of a variable with a
            // non-trivial destructor. So we have to exit the scope of the destructor
            // guards here without calling the destructors and then recreate them after
            // the `suspend_point_1` label.
            tmp3_dtor.cancel();
            tmp2_dtor.cancel();
        }

suspend_point_1:
        int fx = [&]() -> decltype(auto) {
            destructor_guard tmp2_dtor{state->__s1.__tmp2};
            destructor_guard tmp3_dtor{state->__s1.__tmp3};
            return state->__s1.__tmp3.get().await_resume();
        }();

        //  co_return fx * fx;
        state->__promise.return_value(fx * fx);
        goto final_suspend;
    } catch (...) {
        state->__promise.unhandled_exception();
        goto final_suspend;
    }

final_suspend:
    // co_await promise.final_suspend
    {
        state->__tmp4.construct_from([&]() noexcept {
            return state->__promise.final_suspend();
        });
        destructor_guard tmp4_dtor{state->__tmp4};

        if (!state->__tmp4.get().await_ready()) {
            state->__suspend_point = 2;
            state->__resume = nullptr; // mark as final suspend-point

            auto h = state->__tmp4.get().await_suspend(
                std::coroutine_handle<__g_promise_t>::from_promise(state->__promise));

            tmp4_dtor.cancel();
            return static_cast<__coroutine_state*>(h.address());
        }

        state->__tmp4.get().await_resume();
    }

    //  Destroy coroutine-state if execution flows off end of coroutine
    delete state;

    return static_cast<__coroutine_state*>(std::noop_coroutine().address());
}

/////
// The "destroy" function

void __g_destroy(__coroutine_state* s) {
    auto* state = static_cast<__g_state*>(s);

    switch (state->__suspend_point) {
    case 0: goto suspend_point_0;
    case 1: goto suspend_point_1;
    case 2: goto suspend_point_2;
    default: std::unreachable();
    }

suspend_point_0:
    state->__tmp1.destroy();
    goto destroy_state;

suspend_point_1:
    state->__s1.__tmp3.destroy();
    state->__s1.__tmp2.destroy();
    goto destroy_state;

suspend_point_2:
    state->__tmp4.destroy();
    goto destroy_state;

destroy_state:
    delete state;
}
```

    
For a fully compilable version of the final code, see: https://godbolt.org/z/xaj3Yxabn  
  
>完整可编译的最终代码版本请参见：https://godbolt.org/z/xaj3Yxabn  

    
This concludes the 5-part series on understanding the mechanics of C++ coroutines.  
  
>至此，本篇关于理解 C++ 协程机制的五部分系列内容全部结束。  

    
This is probably more information than you ever wanted to know about coroutines, but hopefully it helps you to understand what’s going on under the hood and demystifies them just a bit.  
  
>这可能已经远超你原本想了解的关于协程的内容，但希望它能帮助你理解其底层机制，并在一定程度上消除其神秘感。  

Thanks for making it through to the end!  
Until next time, Lewis.  

---
