const { init } = require("zalojs");
const config = require("./config.json");
const Client = require("zalojs").default;
const fs = require("fs");
const path = require("path");

const prefix = "!";

(async () => {
  const { browser, page } = await init({
    groupName: config.gname,
    groupSelector: config.gselector,
    headless: config.headless,
  });

  const client = new Client(page);

  client.on("message", async (message) => {
    if (message === "!ping") {
      client.send({ message: `!Pong` });
    }
  });

  client.once("ready", () => {
    console.log(`Bot is ready! ${client.user.name}`);
  });
})();
