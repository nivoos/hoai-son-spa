# Hoài Sơn Spa

**An invented example.** There is no such spa: the people, the prices and the messages are all made up.
**Đây là ví dụ hư cấu.** Không có spa nào như vậy: người, giá và tin nhắn đều do chúng tôi nghĩ ra.

A small NIVO package written in the `.nivo` language: blocks say what exists (tables, agents, workflows), and the code inside `run` is plain TypeScript.

[Tiếng Việt](#tiếng-việt)

This example is written in `.nivo` to show the language. TypeScript works just as well: a package may use either one, or both, file by file.

## What is in it

| workflow | how it starts | what it does |
|---|---|---|
| `answer-message` | a customer writes | the AI reads and drafts; a person says yes before anything is sent |
| `book-treatment` | a form at the front desk | books a free hour; a full one waits for a person |
| `remind-tomorrow` | every day at 17:00 | loops over tomorrow's guests; each message waits for a yes, the others are phoned |
| `package-visit` | a visit is used on a card | offers a new card when two visits are left, waits three days, then a person phones |
| `handle-complaint` | called by `answer-message`, or by hand | a person decides; the apology waits for a yes |
| `weekly-post` | every Monday at 09:00 | the AI drafts, a person approves, then it is published |

Every wait has a time limit, and every time limit leads somewhere.

## Folders

```
src/
  package.nivo          the package: what it ships
  workspace.nivo        rooms, settings, AI, the Harness
  people.nivo           departments, policies, users
  accounts.nivo         Zalo, Facebook, AI keys (secret names only)
  objects.nivo          tables and the price list
  events.nivo           facts and the figures that count them
  package-key.ts        plain TypeScript, used as it is
  brain/                what the AI may read
  common/               cells used by several workflows
  reception/            Reception agent: answer, book, remind
  care/                 Care agent: package cards, complaints
  marketing/            Marketing agent: the weekly post
```

## Three commands

```bash
nivo check src                     # faults, at the line of the .nivo file
nivo compile src --out build       # .nivo -> TypeScript
nivoos package build build/package.ts --out seed --published none
```

`nivo` is the [nivo-compiler](https://github.com/nivoos/nivo-compiler). `nivoos` is the NIVO author CLI.

## How to write a step

A step has a title, its input picked from the state, its output, what it reads, at most one act, and its code:

```
step check {
    title = { vi: "Giờ đó còn chỗ không?", en: "Is the hour free?" }
    cell = check-hour
    version = 1
    input {
        day = state.day
    }
    output = Hour
    reads = ["object.query"]

    run(input, reach) {
        // plain TypeScript
    }

    next = room
}
```

To use a cell written elsewhere: `call = SendMessage { provider: …, to: …, text: … }`. A step that sends something out of the spa carries `approval = { by: […], timeout: 2h }`, and the block `after` says where each ending goes.

## What a stranger cannot do yet

- The versions of the packages this example needs (`@starci/nivoos-sdk`, `@starci/nivoos-capabilities`, `@starci/nivoos-provider-templates`, `@starci/nivoos-cli`) and the compiler are **not on npm**. `npm install` in this folder fails today.
- Without a NIVO server you can read the files, but not run a workflow.
- There are no flow tests yet.
- Two booking requests for the same hour in the same second could both get through: the check reads first and writes after.
- The accounts and ids are placeholders. The embeddings address points at your own machine. Before publishing a post, put the Page account into the settings of the step `publish`.

---

## Tiếng Việt

**Ví dụ hư cấu.** Đây là gói NIVO mẫu cho một spa tưởng tượng, viết bằng ngôn ngữ `.nivo`: các khối khai báo có gì (bảng, nhân viên AI, quy trình), còn phần trong `run` là TypeScript bình thường.

Ví dụ này viết bằng `.nivo` để giới thiệu ngôn ngữ. Viết bằng TypeScript cũng được, hoặc dùng cả hai trong cùng một gói.

Spa có sáu quy trình: trả lời khách nhắn tin, đặt lịch, nhắc lịch ngày mai, trừ buổi trong thẻ liệu trình, xử lý khiếu nại và đăng bài hằng tuần. Tin nào gửi cho khách, bài nào đăng lên Trang cũng phải có người đồng ý. Việc gì chờ người thì đều có hạn, và quá hạn thì vẫn có bước tiếp theo.

Ba lệnh:

```bash
nivo check src                     # báo lỗi đúng dòng trong file .nivo
nivo compile src --out build       # dịch ra TypeScript
nivoos package build build/package.ts --out seed --published none
```

Người ngoài hiện chưa chạy được: các gói cần dùng chưa có trên npm, và muốn chạy quy trình thì phải có máy chủ NIVO. Bạn vẫn đọc được toàn bộ mã trong `src/` để biết cách viết.

Còn một chỗ chưa chặn: hai yêu cầu đặt cùng giờ đến đúng một lúc vẫn có thể được ghi cả hai, vì quy trình kiểm tra trước rồi mới ghi.
